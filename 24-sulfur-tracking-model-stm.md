The Sulfur Tracking Model (STM) is a runtime diagnostic subsystem within the CMAQ Community Multiscale Air Quality modeling system that provides mass-conservative attribution of sulfate aerosol to its formation pathways and source origins. Introduced in CMAQv5.3, STM operates as a passive tracer overlay that partitions total modeled sulfate (ASO4) into chemically and physically meaningful sub-fractions without altering the core chemistry computation.

Sources: [STM_MODULE.F](CCTM/src/stm/STM_MODULE.F#L1-L530), [STM_VARS.F](CCTM/src/stm/STM_VARS.F#L1-L129)

## Architectural Overview

STM functions as a diagnostic wrapper that intercepts state changes from the gas-phase chemistry solver and aerosol microphysics module, then attributes those changes to tracked sub-species using proportional scaling. The model does not introduce additional differential equations — instead, it maintains a set of parallel concentration arrays that are updated through mass-conservative redistribution whenever the parent sulfate pool changes.

```mermaid
flowchart TB
    subgraph Driver["CMAQ Science Driver (sciproc.F)"]
        PHOT["Photolysis (PHOT)"]
        CLD["Cloud Chemistry (CLDPROC)"]
        CHEM["Gas/Particle Chemistry (CHEM)"]
        AERO["Aerosol Microphysics (AERO)"]
    end
    
    subgraph STM_Wrappers["STM Diagnostic Layer"]
        STM_GAS_PRE["stm_wrap_gas (b4chem=.TRUE.)"]
        STM_GAS_POST["stm_wrap_gas (b4chem=.FALSE.)"]
        STM_AE["stm_wrap_ae"]
    end
    
    subgraph Tracking["Tracked Species Arrays"]
        ASO4_PATH["Pathway species: ASO4AQ*, ASO4GAS*, ASO4EMIS*, ASO4ICBC*"]
        OSO4_PATH["Organosulfate species: OSO4* (mechanism-dependent)"]
        SULF_NR["Non-reactive tracer: SULF_ICBC"]
    end
    
    PHOT --> CLD --> STM_GAS_PRE
    STM_GAS_PRE --> CHEM
    CHEM --> STM_GAS_POST
    STM_GAS_POST --> AERO
    AERO --> STM_AE
    STM_AE --> ASO4_PATH
    STM_AE --> OSO4_PATH
    STM_AE --> SULF_NR
```

The execution sequence within `sciproc.F` establishes three STM interception points per science time step:

1. **Pre-chemistry snapshot** (`b4chem=.TRUE.`) — preserves ASO4 concentrations before gas-phase chemistry execution for organosulfate conversion tracking
2. **Post-chemistry update** (`b4chem=.FALSE.`) — computes organosulfate formation by comparing pre/post chemistry ASO4 states
3. **Post-aerosol update** — attributes condensation and new particle formation (NPF) fluxes to tracked species

Sources: [sciproc.F](CCTM/src/driver/sciproc.F#L297-L327)

## Species Architecture

STM maintains three species families distinguished by their physical domain and tracking purpose. The species registry in `STM_VARS.F` defines 24 total tracked species across aerosol, organosulfate, and non-reactive categories.

### Aerosol Sulfate Tracers (14 species)

These species partition ASO4 by formation pathway and size mode. Each aerosol species carries a 14-field descriptor including molecular weight, IC/BC surrogates, deposition parameters, and transport flags.

| Species Name | Size Mode | Formation Pathway | MW (g/mol) |
|:-------------|:----------|:------------------|:-----------|
| ASO4AQH2O2J | Accumulation (J) | Aqueous H₂O₂ oxidation | 96.0 |
| ASO4AQO3J | Accumulation (J) | Aqueous O₃ oxidation | 96.0 |
| ASO4AQFEMNJ | Accumulation (J) | O₂ catalyzed by Fe³⁺/Mn²⁺ | 96.0 |
| ASO4AQMHPJ | Accumulation (J) | Methyl hydrogen peroxide oxidation | 96.0 |
| ASO4AQPAAJ | Accumulation (J) | Peroxyacetic acid oxidation | 96.0 |
| ASO4GASJ | Accumulation (J) | Gas-phase OH + SO₂ → SULF condensation | 96.0 |
| ASO4EMISJ | Accumulation (J) | Direct source emissions | 96.0 |
| ASO4ICBCJ | Accumulation (J) | Initial and boundary conditions | 96.0 |
| ASO4GASI | Aitken (I) | Gas-phase condensation | 96.0 |
| ASO4EMISI | Aitken (I) | Direct source emissions | 96.0 |
| ASO4ICBCI | Aitken (I) | Initial and boundary conditions | 96.0 |
| ASO4GASK | Coarse (K) | Gas-phase condensation | 96.0 |
| ASO4EMISK | Coarse (K) | Direct source emissions | 96.0 |
| ASO4ICBCK | Coarse (K) | Initial and boundary conditions | 96.0 |

Sources: [STM_VARS.F](CCTM/src/stm/STM_VARS.F#L81-L100)

### Organosulfate Tracers (9 species, mechanism-dependent)

When using mechanisms that include heterogeneous organosulfate formation chemistry (AE7-based mechanisms), STM tracks the conversion of inorganic sulfate to organosulfate. This pathway is currently limited to the accumulation mode.

| Species Name | Represents | Condition |
|:-------------|:-----------|:----------|
| OSO4J | Total organosulfate in J mode | ae6isoa or CRACMM/CB6R5 mechanisms |
| OSO4AQH2O2J | Organosulfate from H₂O₂ pathway | Same as above |
| OSO4AQO3J | Organosulfate from O₃ pathway | Same as above |
| OSO4AQFEMNJ | Organosulfate from metal-catalyzed pathway | Same as above |
| OSO4AQMHPJ | Organosulfate from MHP pathway | Same as above |
| OSO4AQPAAJ | Organosulfate from PAA pathway | Same as above |
| OSO4GASJ | Organosulfate from gas-phase condensation | Same as above |
| OSO4EMISJ | Organosulfate from emissions | Same as above |
| OSO4ICBCJ | Organosulfate from IC/BC | Same as above |

Sources: [STM_VARS.F](CCTM/src/stm/STM_VARS.F#L102-L116), [AERO_DATA.F](CCTM/src/aero/aero6/AERO_DATA.F#L1210-L1226)

### Non-Reactive Tracer (1 species)

| Species Name | Purpose | MW (g/mol) |
|:-------------|:--------|:-----------|
| SULF_ICBC | Tracks sulfuric acid vapor from initial and boundary conditions | 98.0 |

Sources: [STM_VARS.F](CCTM/src/stm/STM_VARS.F#L118-L124)

## Core Algorithm

STM operates through three fundamental computational patterns: extraction, attribution, and normalization.

### Extraction and Mapping

The `stm_extract_aero` subroutine copies aerosol species concentrations from the CGRID computational array into an internal working array (`aero_conc`), indexed by aerosol species and size mode. The mapping between CGRID positions and internal indices is established once during initialization via `stm_map_aero`, which delegates to the aerosol module's `map_aero` function.

Sources: [STM_MODULE.F](CCTM/src/stm/STM_MODULE.F#L410-L449), [STM_MODULE.F](CCTM/src/stm/STM_MODULE.F#L501-L525)

### Normalization Logic

The central mass-conservation algorithm operates in `stm_wrap_ae`. After aerosol microphysics completes, STM computes the total tracked sulfate for each mode:

```
aso4tot = ASO4GAS + ASO4EMIS + ASO4ICBC + [aqueous species (mode 2 only)]
```

A correction factor is then computed:

```
mscor = ASO4(mode) / aso4tot
```

All tracked sub-species are multiplied by `mscor`, ensuring the sum of tracked components equals the physically modeled ASO4 concentration. This handles numerical drift from floating-point operations and ensures conservation.

For organosulfate tracking, a parallel normalization is applied to the OSO4 family when `organosulf = .TRUE.`.

Sources: [STM_MODULE.F](CCTM/src/stm/STM_MODULE.F#L96-L159)

### Organosulfate Conversion Tracking

The `stm_wrap_gas` subroutine captures the loss of inorganic sulfate to organosulfate during gas-phase chemistry. Before chemistry execution, it snapshots ASO4 concentrations. After chemistry, it computes the fractional change:

```
fso4 = ASO4(after) / ASO4(before)
omfso4 = 1.0 - fso4
```

The lost fraction (`omfso4`) is proportionally distributed from each inorganic tracer to its corresponding organosulfate tracer. This provides attribution of organosulfate formation to the original source pathway of the precursor sulfate.

Sources: [STM_MODULE.F](CCTM/src/stm/STM_MODULE.F#L291-L393)

## Integration Points

STM integrates into the CMAQ science driver at precisely defined positions within the operator-splitting sequence. The calling order matters critically — a known bug in earlier versions arose from incorrect sequencing relative to process analysis updates.

```mermaid
sequenceDiagram
    participant D as sciproc.F
    participant S as STM_MODULE
    participant C as CHEM
    participant A as AERO
    participant PA as PA_UPDATE_AERO
    
    D->>S: STM_WRAP_GAS (b4chem=.TRUE.)
    Note over S: Snapshot ASO4 before chemistry
    D->>C: CHEM (gas/particle chemistry)
    Note over C: May convert ASO4→OSO4
    D->>S: STM_WRAP_GAS (b4chem=.FALSE.)
    Note over S: Compute OSO4 formation from ASO4 change
    D->>A: AERO (microphysics)
    Note over A: Condensation + NPF fluxes
    D->>A: PA_UPDATE_AERO (process analysis)
    D->>S: STM_WRAP_AE
    Note over S: Attribute aero fluxes to tracked species
```

The critical ordering constraint is that `PA_UPDATE_AERO` must execute before `STM_WRAP_AE`, because the former's `COUPLE_PA` call modifies `aero_cond` and `aero_npf` units, which STM depends on for correct flux attribution.

Sources: [sciproc.F](CCTM/src/driver/sciproc.F#L320-L331), [CMAQ-Release-Notes:-Process-Analysis-&-Sulfur-Tracking-Model-(STM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Process-Analysis-&-Sulfur-Tracking-Model-(STM).md#L8-L18)

## Configuration and Activation

STM is controlled through a single environment variable. No additional input files are required — the subsystem reuses the initial conditions, boundary conditions, and emissions files from the base CCTM configuration.

| Parameter | Variable | Default | Valid Values |
|:----------|:---------|:--------|:-------------|
| Sulfur tracking | `STM_SO4TRACK` | `N` | `Y` or `N` |

When activated, the following modifications occur during model initialization:
- Aerosol species indices for all STM tracers are resolved in `AERO_DATA` via `findAero` lookups
- The `stm` logical flag in `RUNTIME_VARS` is set to `.TRUE.`
- Organosulfate indices are conditionally resolved for AE7-based mechanisms

Sources: [CMAQ_UG_ch12_sulfur_tracking.md](DOCS/Users_Guide/CMAQ_UG_ch12_sulfur_tracking.md#L17-L21)

## Output and Post-Processing

When STM is active, standard CMAQ output files (ACONC, CONC, CGRID, DDEP, WDEP) include the additional tracking species beyond the base mechanism species list. These data can be analyzed using standard CMAQ post-processing tools.

| Tool | Purpose |
|:-----|:--------|
| `combine` | Merge multiple daily files or aggregate tracking species |
| `m3tproc` | Compute temporal sums/averages over multiple days |
| `verdi` | Interactive data visualization |

The output species naming convention embeds the size mode suffix (`I`, `J`, `K`) to distinguish Aitken, accumulation, and coarse mode tracers.

Sources: [CMAQ_UG_ch12_sulfur_tracking.md](DOCS/Users_Guide/CMAQ_UG_ch12_sulfur_tracking.md#L25-L30), [STM_VARS.F](CCTM/src/stm/STM_VARS.F#L86-L99)

## Mechanism Compatibility

STM requires aerosol mechanism version AE6 or AE7. Organosulfate tracking is conditionally available based on the chemical mechanism configuration.

| Mechanism Family | Aerosol Version | Organosulfate Tracking |
|:-----------------|:----------------|:----------------------|
| racm2_ae6_aq | AE6 | No |
| saprc07tc_ae6_aq | AE6 | No |
| cb6r3_ae7_aq | AE7 | Yes (if ae6isoa flag) |
| cb6r5_ae7_aq | AE7 | Yes |
| cb6r5m_ae7_aq | AE7 | Yes |
| cb6r5hap_ae7_aq | AE7 | Yes |
| cracmm1_aq | AE7 | Yes |
| cracmm1amore_aq | AE7 | Yes |
| cracmm2 | AE7 | Yes |
| saprc07tic_ae7i_aq | AE7I | Yes |

Sources: [AERO_DATA.F](CCTM/src/aero/aero6/AERO_DATA.F#L1210-L1226), [CMAQ_UG_ch12_sulfur_tracking.md](DOCS/Users_Guide/CMAQ_UG_ch12_sulfur_tracking.md#L55-L67)

## Related Pages

- For source apportionment of all pollutants including sulfate, see [Integrated Source Apportionment Method (ISAM)](22-integrated-source-apportionment-method-isam)
- For sensitivity analysis of sulfate to emissions parameters, see [Decoupled Direct Method (DDM-3D)](23-decoupled-direct-method-ddm-3d)
- For process-level rate diagnostics that complement STM attribution, see [Process Analysis (IPR, IRR, Budget Tool)](25-process-analysis-ipr-irr-budget-tool)