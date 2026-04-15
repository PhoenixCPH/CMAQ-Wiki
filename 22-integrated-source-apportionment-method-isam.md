The Integrated Source Apportionment Method (ISAM) is an instrumented extension of the CMAQ modeling system that computes source-attributed concentrations for ozone, particulate matter, hazardous air pollutants, and other modeled species within a **single simulation**. Unlike brute-force zero-out or sensitivity approaches that require multiple model runs, ISAM tracks emissions from user-defined sources through every physical and chemical process — transport, diffusion, gas-phase chemistry, aerosol dynamics, cloud processing, and deposition — maintaining a running ledger of each source's contribution to every grid cell's concentration field.

This document covers the architectural design, compilation workflow, runtime configuration, and output interpretation of CMAQ-ISAM. It is intended for developers integrating ISAM into production workflows or extending its capabilities.

## Architectural Overview

ISAM operates by maintaining a parallel concentration array `ISAM(C,R,L,S,T)` that mirrors the base CMAQ species array `CGRID`, augmented by an additional tag dimension `T`. Each tag corresponds to a user-defined source category (e.g., "EGU" for electric generating units, "BIO" for biogenic emissions), plus three system-reserved tags for boundary conditions (`BCO`), initial conditions (`ICO`), and untracked emissions (`OTH`). The core design principle is **mass conservation**: at every time step, the sum of all tag contributions for a tracked species must equal the bulk concentration computed by the base model.

```mermaid
graph TB
    subgraph "Driver Layer [driver.F]"
        SA_DIM["SA_DIM: Parse control file,<br/>allocate tag dimensions"]
        PISAM_INIT["PISAM_INIT: Allocate<br/>ISAM concentration array"]
        SA_ARRAY_INIT["SA_ARRAY_INIT: Initialize<br/>from ICON or restart"]
        WR_SA["WR_SA: Write instantaneous<br/>SA_CONC output"]
        WR_AVG_SA["WR_AVG_SA: Write hourly-averaged<br/>SA_ACONC output"]
        WR_SA_CGRID["WR_SA_CGRID: Write<br/>restart file SA_CGRID"]
    end

    subgraph "Emissions Processing"
        SA_VDEMIS["Map emissions to<br/>tagged species by stream/region"]
    end

    subgraph "Transport & Diffusion"
        SA_ADV["Advection: BCON species<br/>tracking in boundary cells"]
        SA_DIFF["Vertical diffusion:<br/>SA_TRI / SA_MATRIX1"]
    end

    subgraph "Gas-Phase Chemistry [SA_IRR_DEFN.F]"
        SA_IRR_EXTRACT["SA_IRR_EXTRACT: Extract<br/>ISAM tags to working array"]
        SA_IRR_UNBLOCKED["SA_IRR_UNBLOCKED: Apportion<br/>reaction products to reactant tags"]
        SA_IRR_UPLOAD["SA_IRR_UPLOAD: Upload updated<br/>tags back to ISAM array"]
    end

    subgraph "Aerosol Dynamics [SA_WRAP_AE.F]"
        SA_WRAP_AE["SA_WRAP_AE: Apportion<br/>condensation/evaporation/NPF"]
    end

    subgraph "Deposition"
        SA_DEP["Apportion dry/wet deposition<br/>fluxes to source tags"]
    end

    SA_DIM --> PISAM_INIT
    PISAM_INIT --> SA_ARRAY_INIT
    SA_ARRAY_INIT --> SA_VDEMIS
    SA_VDEMIS --> SA_ADV
    SA_ADV --> SA_DIFF
    SA_DIFF --> SA_IRR_EXTRACT
    SA_IRR_EXTRACT --> SA_IRR_UNBLOCKED
    SA_IRR_UNBLOCKED --> SA_IRR_UPLOAD
    SA_IRR_UPLOAD --> SA_WRAP_AE
    SA_WRAP_AE --> SA_DEP
    SA_DEP --> WR_SA
    SA_DEP --> WR_AVG_SA
    SA_DEP --> WR_SA_CGRID
```

Sources: [driver.F](CCTM/src/driver/driver.F#L139-L587), [sa_dim.F](CCTM/src/isam/sa_dim.F#L1-L102), [PISAM_DEFN.F](CCTM/src/isam/PISAM_DEFN.F#L1-L82), [sa_array_init.F](CCTM/src/isam/sa_array_init.F#L1-L245)

## Core Data Structures

The ISAM module is organized around several key Fortran modules and arrays defined in `SA_DEFN.F` and `PISAM_DEFN.F`:

| Component | Module / File | Purpose |
|-----------|--------------|---------|
| `ISAM(:,:,:,:,:)` | `SA_DEFN.F` | Primary 5D tag concentration array: `(col, row, layer, species, tag)` |
| `PISAM(:,:,:,:,:)` | `PISAM_DEFN.F` | Parallel target array (analogous to `PCGRID` for `CGRID`), allocated with halo cells for MPI |
| `AISAM(:,:,:,:,:)` | `SA_DEFN.F` | Hourly-averaged accumulation array, written to `SA_ACONC` |
| `ISAM_SPEC(:,:)` | `SA_DEFN.F` | Species name mapping: `(species_index, tag_index)` |
| `TAGNAME(:)` | `SA_DEFN.F` | Tag label strings (user-defined + `BCO`, `OTH`, `ICO`, optionally `BID`) |
| `TAGCLASSES` | `SA_DEFN.F` | Comma-delimited string of active tag classes (e.g., `OZONE, SULFATE`) |
| `NSPC_SA` | `SA_DEFN.F` | Number of tracked species (derived from tag classes + chemical mechanism) |
| `NTAG_SA` | `SA_DEFN.F` | Total number of tags = user-defined + 3 (or 4 with bidirectional NH₃) |
| `N_SPCTAG` | `SA_DEFN.F` | Product `NSPC_SA × NTAG_SA` — total number of output variables per file |

The tag index ordering is deterministic: user-defined tags occupy indices `1..NTAGS`, followed by `BCO` (boundary conditions), `OTH` (other/untagged), and `ICO` (initial conditions). When bidirectional NH₃ exchange is active, a `BID` tag is appended before `BCO`.

Sources: [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L25-L85), [PISAM_DEFN.F](CCTM/src/isam/PISAM_DEFN.F#L10-L18), [sa_dim.F](CCTM/src/isam/sa_dim.F#L63-L71)

## Tag Classes and Species Mapping

Tag classes define which model species are tracked. Each tag class maps to a mechanism-specific species list defined in `SA_DEFN.F`. The 19 defined classes and their coverage are:

| Tag Class | Tracked Species | Mechanism Dependency |
|-----------|----------------|---------------------|
| `SULFATE` | ASO4J, ASO4I, SO2, SULF, SULRXN (+ DMS in CB6R5/CB6R5M) | Yes (DMS presence) |
| `NITRATE` | ANO3J/I, HNO3, NO, NO2, NO3, HONO, N2O5, PAN family, NTR, INTR | Yes (mechanism-specific nitrogen species) |
| `AMMONIUM` | ANH4J/I, NH3 | No |
| `EC` | AECJ, AECI | No |
| `OA_TOT` | All organic aerosol species (primary + secondary) | Yes (SOA species per mechanism) |
| `NVPOA` | APOC, APNCOM (non-volatile primary OA) | No |
| `VOC` | Mechanism-specific VOCs + CO | Yes (27+ species for CB6 family) |
| `PM_IONS` | ANAJ/I, AMGJ, AKJ, ACAJ, AFEJ, AALJ, ASIJ, ATIJ, AMNJ, AOTHRI/J | No |
| `OZONE` | All NITRATE species + all VOC species | Yes |
| `CHLORINE` | ACLI/J, HCL | No |
| `PM_TOT` | All PM species (union of SULFATE, NITRATE, AMMONIUM, EC, OA_TOT, PM_IONS) | Yes |
| `HAP_GAS` | Formaldehyde, acetaldehyde, 1,3-butadiene, acrolein, Cl₂ | Yes (mechanism-specific) |
| `HAP_AERO` | Ni, Pb, Cr(III), Cr(VI), Be, Cd, diesel PM, Mn, As | Yes |
| `HAP_TOT` | HAP_GAS + HAP_AERO | Yes |
| `URBAN_TOXICS` | Classic urban air toxics | Yes |
| `PAH_TEQ` | Non-reactive PAH tracers (toxicity-equivalent lumped) | Yes |
| `BENAPYRENE` | Gas + aerosol benzo[a]pyrene | Yes |
| `MERCURY` | Gas + aerosol mercury species | Yes |
| `ALL` | Every modeled species | Yes |

The species resolution occurs in `GET_NSPC_SA`, which iterates over the `DEFINED_CLASSES` array and populates `ISAM_SPEC` by matching against the active chemical mechanism's species list (`CGRID_NAME`). For aerosol species, the procedure further resolves mode-specific names (Aitken, accumulation, coarse) and links gas-phase counterparts for reversible partitioning.

Sources: [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L91-L96), [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L700-L899), [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L1000-L1399)

## Gas-Phase Chemistry Apportionment

The chemistry apportionment engine resides in `SA_IRR_DEFN.F`, specifically in the `SA_IRR_UNBLOCKED` subroutine. The algorithm operates at the level of individual chemical reactions, tracking how source contributions to reactant species propagate to product species.

### Source Probability Framework

For each reaction, ISAM computes a **source probability** — the likelihood that a given tag contributed to the reaction's product formation. The computation depends on the number of reactants and the active bias scheme:

- **Single-reactant reactions**: The source probability equals the fractional contribution of each tag to that reactant.
- **Two-reactant reactions**: The bias scheme determines whether the product is attributed to the NOx-containing reactant, the VOC-containing reactant, both equally, or based on the H₂O₂/HNO₃ production ratio.
- **Three-reactant reactions**: Extended combinatorial logic across all reactant combinations.

### Ozone Weighting Schemes

The `ISAM_O3_WEIGHTS` runtime variable (default: 5) controls how reaction products are attributed when multiple reactants contribute:

| Option | Behavior | Weighted Species |
|--------|----------|-----------------|
| 1 | Equal assignment | None |
| 2 | NOx-only weighting | NO, NO₂, NO₃, HONO, ANO₃ |
| 3 | NOx + VOC + radicals | Option 2 species + OVOCs, peroxy radicals, XO₂/XO₂H |
| 4 | VOC-only weighting | OVOCs, peroxy radicals, XO₂/XO₂H |
| 5 | Dynamic (NOx vs VOC limiting) | Toggles between Option 2 and Option 4 based on PH₂O₂/PHNO₃ ratio |

When `ISAM_O3_WEIGHTS = 5`, the `ISAM_NOX_CASE` and `ISAM_VOC_CASE` variables define the specific weighting schemes for NOx-limited and VOC-limited regimes, respectively. The transition threshold is controlled by `VOC_NOX_TRANS` (default: 0.35), comparing the ratio of H₂O₂ production rate to HNO₃ production rate — a well-established indicator of ozone sensitivity from Sillman (1995).

```mermaid
flowchart LR
    A["Extract ISAM tags<br/>SOLD(ktag, species)"] --> B["Compute reaction rates<br/>RXRAT = RK × YCRATES"]
    B --> C{"ISAM_O3_WEIGHTS?"}
    C -->|"1-4"| D["Fixed bias scheme"]
    C -->|"5"| E["Compute PH2O2/PHNO3"]
    E --> F{"> VOC_NOX_TRANS?"}
    F -->|"Yes (NOx-limited)"| G["Apply ISAM_NOX_CASE"]
    F -->|"No (VOC-limited)"| H["Apply ISAM_VOC_CASE"]
    D --> I["Compute SOURCE_PROBABILITY<br/>per tag per reaction"]
    G --> I
    H --> I
    I --> J["Apportion product formation<br/>Δ(ktag) = PROD × PROBABILITY"]
    J --> K["Apply loss scaling<br/>exponential decay model"]
    K --> L["Rebalance: adjust tags<br/>to match bulk concentration"]
    L --> M["Upload to ISAM array"]
```

Sources: [SA_IRR_DEFN.F](CCTM/src/isam/SA_IRR_DEFN.F#L1400-L1599), [SA_IRR_DEFN.F](CCTM/src/isam/SA_IRR_DEFN.F#L1800-L1999), [SA_IRR_DEFN.F](CCTM/src/isam/SA_IRR_DEFN.F#L2000-L2109)

## Aerosol Dynamics Apportionment

Aerosol processing introduces unique challenges for source apportionment because mass transfers between gas and particle phases through reversible equilibrium. The `SA_WRAP_AE.F` wrapper handles this by preserving tag fractions during phase transitions.

For **reversible partitioning** (`REV` volatility type), ISAM first explicitly handles coarse-mode transfers where condensation is gas-phase driven and evaporation is aerosol-phase driven. Then it applies uniform apportionment across gas and fine modes at equilibrium, using the combined bulk concentration as the reference denominator:

```
TAG_FRAC(C,R,L) = ISAM₀(C,R,L,JGAS,K) / BULK₀(C,R,L,JGAS) × AERO_COND(C,R,L,CAER)
```

For **irreversible condensation** (`IRV`), tag mass follows the condensational flux proportionally. For **nonvolatile** species (`NVL`), the tag fraction remains fixed since no phase transfer occurs.

The wrapper also handles secondary organic aerosol (SOA) formation, new particle formation (NPF), and aerosol sedimentation, with SOA apportionment tracking the oxidation pathway from VOC precursors through gas-phase oxidation products to their aerosol counterparts.

Sources: [SA_WRAP_AE.F](CCTM/src/isam/SA_WRAP_AE.F#L1-L200), [SA_WRAP_AE.F](CCTM/src/isam/SA_WRAP_AE.F#L200-L404)

## Transport and Diffusion

ISAM integrates into the transport operators through specialized solver variants:

- **Vertical diffusion**: `SA_TRI` (Thomas algorithm for tridiagonal systems) and `SA_MATRIX1` (ACM1 convective solver) operate on the `N_SPCTAG` dimension, solving the vertical transport equation for all species-tag combinations simultaneously. These are called from the vertical diffusion modules in place of the standard `TRI` and `MATRIX1` routines.
- **Advection**: Boundary condition contributions are tracked via the `BCON_SPC` logical array, which flags species-tag combinations associated with the `BCO` tag for special handling at domain boundaries.
- **Horizontal diffusion**: Tagged species are mapped through `MAP_DIFFtoSA` and `MAP_ADVtoSA` index arrays that align the ISAM species ordering with the diffusion and advection module expectations.

Sources: [sa_tri.f](CCTM/src/isam/sa_tri.f#L1-L109), [sa_matrix1.f](CCTM/src/isam/sa_matrix1.f#L1-L113), [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L35-L40)

## Build Configuration

ISAM is compiled as an integral part of CCTM. The build process requires:

### 1. Enable ISAM in the Build Script

In `bldit_cctm.csh`, uncomment the ISAM flag:

```csh
set ISAM_CCTM
```

This triggers the preprocessor to define the `isam` flag, which activates `#ifdef isam` blocks throughout the codebase — particularly in the gas-phase chemistry solvers where `SA_IRR_DEFN` is imported.

### 2. Solver Compatibility

ISAM is implemented for the **EBI (Error-Bounded Implicit)** gas-phase chemistry solver. When using mechanisms that default to the Rosenbrock solver (e.g., CB6R5M for hemispheric simulations), the build script must be modified to select EBI instead. The Rosenbrock solver path does not currently include ISAM instrumentation.

### 3. I/O API Considerations

Standard I/O API v3.2 supports up to `MXFILE3=256` open files with `MXVARS3=2048` variables each. ISAM configurations tracking many sources and tag classes can exceed these limits. For large-scale apportionment studies, the `ioapi-3.2-large` variant (available from CMAS Center) provides expanded limits at the cost of increased memory consumption.

### 4. Compilation Flow

When `ISAM_CCTM` is set, the build system:
1. Adds `CCTM/src/isam/` to the source file list
2. Defines the `isam` preprocessor flag for all CCTM source files
3. Links the ISAM object files into the CCTM executable
4. Ensures `SA_DEFN` and `PISAM_DEFN` modules are available to the driver

Sources: [DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md](DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md#L44-L72), [hrsolver.F](CCTM/src/gas/ebi_cb6r5_ae7_aq/hrsolver.F#L35-L38)

## Runtime Configuration

ISAM is controlled through environment variables in the run script and a text-based control file.

### Environment Variables

| Variable | Values | Description |
|----------|--------|-------------|
| `CTM_ISAM` | `Y`/`N` | Master switch to enable ISAM processing |
| `SA_IOLIST` | path | Path to the ISAM control file |
| `ISAM_BLEV_ELEV` | `MIN MAX` | Vertical layer range for instantaneous output (`SA_CONC`) |
| `AISAM_BLEV_ELEV` | `MIN MAX` | Vertical layer range for averaged output (`SA_ACONC`) |
| `ISAM_NEW_START` | `Y`/`N` | `Y` for cold start (use ICON), `N` for warm start (use `ISAM_PREVDAY`) |
| `ISAM_PREVDAY` | path | Path to previous day's `SA_CGRID` restart file |
| `ISAM_O3_WEIGHTS` | `1-5` | Ozone production weighting scheme (default: 5) |
| `ISAM_NOX_CASE` | `1-4` | Weighting for NOx-limited regime (used when O3_WEIGHTS=5) |
| `ISAM_VOC_CASE` | `1-4` | Weighting for VOC-limited regime (used when O3_WEIGHTS=5) |
| `VOC_NOX_TRANS` | float ≥ 0 | PH₂O₂/PHNO₃ threshold for regime switching (default: 0.35) |

### Control File Format (`SA_IOLIST`)

The control file uses a fixed-format, pipe-delimited structure:

```
!!! Comment lines start with three exclamation marks
TAG CLASSES     |OZONE, SULFATE

TAG NAME        |EGU
REGION(S)       |EVERYWHERE
EMIS STREAM(S)  |PT_EGU

TAG NAME        |BIO
REGION(S)       |NY
EMIS STREAM(S)  |BIOG

ENDLIST eof
```

Each user-defined tag requires a three-line block:
1. **TAG NAME**: Short identifier (≤3 characters recommended; underscores prohibited)
2. **REGION(S)**: `EVERYWHERE` for domain-wide, or comma-delimited region names from the DESID regions file
3. **EMIS STREAM(S)**: Comma-delimited emission stream labels matching the base CMAQ configuration

The control file parser in `RD_SA_IO_LIST` validates the delimiter presence, tag name uniqueness, and tag class definitions before proceeding to species mapping.

Sources: [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L280-L400), [isam_control.2018_12NE3.txt](CCTM/scripts/isam_control.2018_12NE3.txt#L1-L48)

## Inline Emissions and Special Sources

ISAM supports apportionment of inline (computed during simulation) emission sources:

| Emission Stream | Source | Control File Label |
|----------------|--------|-------------------|
| `BIOG` | BEIS biogenic emissions | `BIOG` |
| `MIOG` | MEGAN biogenic emissions | `MIOG` |
| `MGEGM` | Marine gas emissions | `MGEGM` |
| `LTNG` | Lightning NO emissions | `LTNG` |
| `ASEA` | Sea spray aerosol | `ASEA` |
| `DUST` | Wind-blown dust | `DUST` |
| `PVO3` | Potential vorticity ozone incursion | `PVO3` |

The `PVO3` stream is unique — it tracks ozone introduced at the model top boundary through stratospheric-tropospheric exchange, activated when the base model's `CTM_PVO3` option is enabled.

For bidirectional NH₃ exchange, setting `CTM_ABFLUX = Y` in the run script and including `AMMONIUM` in the tag classes automatically generates a `BID` tag that attributes concentrations to fertilizer and biogenic NH₃ emissions, including the evasion of previously deposited NH₃.

Sources: [SA_DEFN.F](CCTM/src/isam/SA_DEFN.F#L240-L260), [DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md](DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md#L100-L140)

## Output Files

ISAM produces five dedicated output files, each using the I/O API gridded data format:

| File | Environment Variable | Content | Dimensions |
|------|---------------------|---------|------------|
| `SA_CONC` | `SA_CONC_1` | Instantaneous apportioned concentrations | `(COL, ROW, LAYER[ISAM_BLEV:ELEV], N_SPCTAG, TSTEP)` |
| `SA_ACONC` | `SA_ACONC_1` | Hourly-averaged apportioned concentrations | `(COL, ROW, LAYER[AISAM_BLEV:ELEV], N_SPCTAG, TSTEP)` |
| `SA_CGRID` | `SA_CGRID_1` | Full restart file (all layers, all tags) | `(COL, ROW, NLAYS, N_SPCTAG, TSTEP)` |
| `SA_DD` | `SA_DD_1` | Hourly apportioned dry deposition | `(COL, ROW, 1, N_SPCTAG, TSTEP)` |
| `SA_WD` | `SA_WD_1` | Hourly apportioned wet deposition | `(COL, ROW, 1, N_SPCTAG, TSTEP)` |

Variable names follow the convention `<SPEC>_<TAG>` (e.g., `SO2_EGU`, `O3_BCO`, `ANO3J_OTH`). Units are `ppmV` for gas-phase species and `micrograms/m**3` for aerosol species. Deposition files use `kg/hectare`.

The variable naming logic in `op_sa.F` constructs names by concatenating the species name with the tag suffix: `BCO` for boundary conditions, `ICO` for initial conditions, `OTH` for untracked sources, and the user-defined tag name for emission sources.

Sources: [op_sa.F](CCTM/src/isam/op_sa.F#L60-L130), [wr_sa.F](CCTM/src/isam/wr_sa.F#L80-L161), [wr_avg_sa.F](CCTM/src/isam/wr_avg_sa.F#L80-L200), [wr_sa_cgrid.F](CCTM/src/isam/wr_sa_cgrid.F#L60-L130), [sa_opwddep.F](CCTM/src/isam/sa_opwddep.F#L50-L138)

## Interpreting the OTH Tag

The `OTH` (Other) tag captures contributions from three categories:

1. **Untagged emission streams**: Emissions present in the base model but not listed in the control file's `EMIS STREAM(S)` entries (e.g., inline biogenics, lightning, dust when excluded to reduce computational cost).
2. **Untracked precursor species**: Intermediate species that influence target species formation but are not included in the selected tag classes (e.g., minor radical species affecting ozone production).
3. **Non-emission sources**: Processes that create species independently of tagged emissions, such as background methane oxidation producing ozone, or constant background concentration fields.

A non-negligible `OTH` contribution does not necessarily indicate an error — it reflects the scope of the apportionment study as defined by the tag class and emission stream selections.

Sources: [DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md](DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md#L155-L185)

## Conservation and Rebalancing

ISAM enforces mass conservation through a rebalancing step after chemistry processing. The `SA_IRR_UNBLOCKED` subroutine computes the net change in bulk concentration from the chemistry solver, then adjusts tag contributions to match. When the loss factor exceeds a threshold (approximately 14.0, corresponding to retention of ~10⁻⁶ of initial concentration), tags are scaled proportionally to the final bulk concentration. A small concentration floor (`DCONMIN_TAG ≈ 10⁻²³`) prevents numerical underflow in subsequent time steps.

After aerosol processing, `SA_WRAP_AE` performs a similar reconciliation, ensuring that tag sums equal the bulk aerosol concentration after condensation, evaporation, and nucleation.

Sources: [SA_IRR_DEFN.F](CCTM/src/isam/SA_IRR_DEFN.F#L1850-L1950), [SA_WRAP_AE.F](CCTM/src/isam/SA_WRAP_AE.F#L140-L200)

## Post-Processing with COMBINE

ISAM output files contain `N_SPCTAG` variables, which can be large. The `combine` postprocessor is used to aggregate tagged species into summary metrics. Two species definition files are typically prepared:
- One for the tagged output (`SA_ACONC`, `SA_DRYDEP`, `SA_WETDEP`) to sum contributions across tags for each species
- One for the bulk output (`ACONC`, `DRYDEP`, `WETDEP`) to verify that tag sums equal bulk concentrations

The verification equation is:

```
Σ(species_TAGᵢ for all tags i) = species_bulk
```

For example: `SO2_EGU + SO2_BIO + SO2_BCO + SO2_OTH + SO2_ICO = SO2` (from `ACONC`).

Sources: [DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_ISAM.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_ISAM.md#L340-L420)

## Debug and Diagnostic Output

Compiling with `verbose_isam` preprocessor flag enables detailed diagnostic logging:
- Per-cell reaction budgets via `REPORT_ISAM_BUDGET`
- Source concentration tracking at each chemistry substep
- H₂O₂/HNO₃ production ratio diagnostics for Option 5 weighting
- Mass balance verification between tag sums and bulk concentrations

The `WRITE_CELL` logical can be set at runtime to focus diagnostics on a specific grid cell for detailed investigation.

Sources: [SA_IRR_DEFN.F](CCTM/src/isam/SA_IRR_DEFN.F#L85-L95), [SA_IRR_DEFN.F](CCTM/src/isam/SA_IRR_DEFN.F#L1950-L2000)

## Limitations and Considerations

- **Solver restriction**: ISAM is only implemented for the EBI chemistry solver. The Rosenbrock solver path lacks ISAM instrumentation.
- **Approximation nature**: ISAM apportionment makes assumptions about which reactants dominate product formation. The weighting schemes (Options 1-5) represent different approximations of the true source-receptor relationship.
- **Tag configuration dependence**: Results for the same user-defined tag may vary depending on the overall tag class selection and control file content, as the rebalancing algorithm distributes residual mass among active tags.
- **Memory scaling**: The 5D ISAM array scales as `NCOLS × NROWS × NLAYS × NSPC_SA × NTAG_SA`. For large domains with many tags, memory requirements can be significant.
- **SOA reversibility**: The treatment of reversible gas-particle partitioning is a simplification — true source mixing during phase transfer is approximated by uniform fractional distribution.

Sources: [DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md](DOCS/Users_Guide/CMAQ_UG_ch11_ISAM.md#L185-L220), [DOCS/Release_Notes/CMAQ-Release-Notes:-Instrumented-Models:-CMAQ-ISAM.md](DOCS/Release_Notes/CMAQ-Release-Notes:-Instrumented-Models:-CMAQ-ISAM.md#L1-L40)

## Key References

- Kwok, R.H.F., Napelenok, S.L., & Baker, K.R. (2013). Implementation and evaluation of PM2.5 source contribution analysis in a photochemical model. *Atmospheric Environment*, 80, 398–407.
- Kwok, R.H.F., Baker, K.R., Napelenok, S.L., & Tonnesen, G.S. (2015). Photochemical grid model implementation of VOC, NOx, and O₃ source apportionment. *Geosci. Model Dev.*, 8, 99-114.
- Sillman, S. (1995). The use of NOy, H₂O₂, and HNO₃ as indicators for ozone-NOx-hydrocarbon sensitivity in urban locations. *J. Geophys. Res.*, 100, 14175-14188.
- Tonnesen, G.S. & Dennis, R.L. (2000a,b). Analysis of radical propagation efficiency to assess ozone sensitivity. *J. Geophys. Res.*, 105, 9213-9227.