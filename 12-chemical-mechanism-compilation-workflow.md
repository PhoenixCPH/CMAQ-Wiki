The chemical mechanism compilation workflow transforms human-readable mechanism definitions into Fortran 90 modules that the CMAQ Chemical Transport Model (CCTM) links at compile time. This process is orchestrated by the **CHEMMECH** utility, which parses mechanism definition files (`.def`), cross-references species namelists, and generates two core modules: `RXNS_DATA_MODULE.F90` (reaction data) and `RXNS_FUNC_MODULE.F90` (rate computation functions). Understanding this workflow is essential for developers who need to customize existing mechanisms, integrate new chemical schemes, or troubleshoot compilation failures.

Sources: [README.md](UTIL/chemmech/README.md#L1-L50), [chemmech.f](UTIL/chemmech/src/chemmech.f#L1-L60)

## Architecture Overview

The mechanism compilation pipeline operates as a multi-stage transformation system. Raw mechanism definitions and species metadata flow through the CHEMMECH processor, which produces Fortran modules consumed by both the CCTM build system and auxiliary tools like KPP (Kinetic PreProcessor) and the EBI (Euler Backward Iterative) solver generator.

```mermaid
flowchart TD
    subgraph Inputs
        A[mech_MECH.def<br/>Mechanism Definition]
        B[GC_MECH.nml<br/>Gas Species Namelist]
        C[AE_MECH.nml<br/>Aerosol Species Namelist]
        D[NR_MECH.nml<br/>Non-Reactive Namelist]
        E[TR_nml<br/>Tracer Namelist]
        F[map_chemistry_spc.F90<br/>Mapping Routine]
    end

    subgraph "CHEMMECH Processor"
        G[Parser &<br/>Symbol Table Builder]
        H[Stoichiometric<br/>Matrix Generator]
        I[Rate Expression<br/>Compiler]
    end

    subgraph "Primary Outputs"
        J[RXNS_DATA_MODULE.F90<br/>Species & Reaction Data]
        K[RXNS_FUNC_MODULE.F90<br/>Rate Functions]
    end

    subgraph "Auxiliary Outputs"
        L[mech_MECH.eqn<br/>KPP Equations File]
        M[mech_MECH.spc<br/>KPP Species File]
        N[SPCS.ext<br/>Species Inventory]
        O[F0AM Box Model Files]
    end

    subgraph Downstream
        P[CCTM Build System<br/>bldmake + Makefile]
        Q[create_ebi<br/>EBI Solver Generator]
        R[inline_phot_preproc<br/>Photolysis Data]
    end

    A --> G
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H
    H --> I
    I --> J
    I --> K
    I --> L
    I --> M
    I --> N
    I --> O
    J --> P
    K --> P
    J --> Q
    K --> Q
    J --> R
```

The pipeline divides into three logical phases: **definition parsing** (reading the `.def` file and building the reaction graph), **namelist reconciliation** (mapping mechanism species to CCTM's `CGRID` index space via `MAP_CHEMISTRY_SPECIES`), and **code generation** (emitting parameterized Fortran 90 modules). Each phase validates a different dimension of mechanism correctness.

Sources: [chemmech.f](UTIL/chemmech/src/chemmech.f#L35-L70), [map_chemistry_spc.F90](UTIL/chemmech/src/map_chemistry_spc.F90#L1-L50), [run_chemmech.csh](UTIL/chemmech/scripts/run_chemmech.csh#L100-L160)

## Compilation Workflow Phases

### Phase 1: Build the CHEMMECH Executable

The first step compiles the CHEMMECH processor itself. The build script `bldit_chemmech.csh` sources `config_cmaq.csh` to establish compiler paths and flags, then copies source files from `UTIL/chemmech/src/` into a versioned build directory (`BLD_chemmech_v55_intel`) and invokes `make`. The Makefile supports Intel, GCC, PGI, and NVHPC compilers through conditional blocks.

```
cd UTIL/chemmech/scripts
./bldit_chemmech.csh intel
```

The resulting `CHEMMECH.exe` binary resides in the build directory and is stateless—it requires environment variables to locate input files at runtime. This separation between build-time and run-time configuration allows a single executable to process any mechanism without recompilation.

Sources: [bldit_chemmech.csh](UTIL/chemmech/scripts/bldit_chemmech.csh#L1-L98), [Makefile](UTIL/chemmech/src/Makefile#L1-L60)

### Phase 2: Execute CHEMMECH with Mechanism-Specific Inputs

The run script `run_chemmech.csh` sets environment variables that control input file paths, output destinations, and processing options. The `MECH` variable selects the target mechanism subdirectory under `CCTM/src/MECHS/`, and the script constructs paths to the required namelists and definition file.

```
cd UTIL/chemmech/scripts
./run_chemmech.csh intel
```

Key environment variables and their roles:

| Variable | Purpose | Default Pattern |
|:---------|:--------|:----------------|
| `MECH` | Mechanism identifier | `cb6r5_ae7_aq` |
| `MECHDEF` | Mechanism definition file path | `${CHEMMECH_INPUT}/mech_${MECH}.def` |
| `gc_matrix_nml` | Gas species namelist | `${CHEMMECH_INPUT}/GC_${MECH}.nml` |
| `ae_matrix_nml` | Aerosol species namelist | `${CHEMMECH_INPUT}/AE_${MECH}.nml` |
| `nr_matrix_nml` | Non-reactive namelist | `${CHEMMECH_INPUT}/NR_${MECH}.nml` |
| `USE_SPCS_NAMELISTS` | Validate species against namelists | `T` |
| `OUTDIR` | Output directory | `${CHEMMECH_DIR}/output/${MECH}` |
| `COMPUTE_DELTA_ATOMS` | Append elemental balance data | `F` |
| `NAMELISTS_LIST_ATOMS` | Read atom composition from namelist comments | `T` |

When `USE_SPCS_NAMELISTS` is true, CHEMMECH validates every species referenced in the `.def` file against the four namelists (GC, AE, NR, TR). Mismatches produce fatal errors, ensuring mechanism definitions stay synchronized with CCTM's species index space. The `MAP_CHEMISTRY_SPECIES` function in the generated `RXNS_FUNC_MODULE.F90` embeds this mapping at runtime.

Sources: [run_chemmech.csh](UTIL/chemmech/scripts/run_chemmech.csh#L50-L160), [README.md](UTIL/chemmech/README.md#L60-L120)

### Phase 3: Deploy Generated Modules to the Mechanism Directory

After successful execution, the output directory contains the generated Fortran modules alongside copies of the input namelists. These modules must be placed in the corresponding mechanism subdirectory under `CCTM/src/MECHS/` so the CCTM build system can find them. The standard mechanism directories (`cb6r3_ae7_aq`, `cracmm1_aq`, etc.) already contain pre-generated modules; developers modifying a mechanism replace these files with newly generated versions.

The deployment path follows this pattern:

```
cp ${OUTDIR}/RXNS_DATA_MODULE.F90 ${CMAQ_REPO}/CCTM/src/MECHS/${MECH}/
cp ${OUTDIR}/RXNS_FUNC_MODULE.F90 ${CMAQ_REPO}/CCTM/src/MECHS/${MECH}/
```

Sources: [run_chemmech.csh](UTIL/chemmech/scripts/run_chemmech.csh#L160-L200), [RXNS_DATA_MODULE.F90](CCTM/src/MECHS/cb6r3_ae7_aq/RXNS_DATA_MODULE.F90#L1-L30)

## Mechanism Definition File Structure

The `.def` file is the central input to CHEMMECH. It follows a grammar derived from Gery and Crouse (1990) with extensions for modern atmospheric chemistry. The file consists of six sequential blocks, each delimited by specific keywords.

```mermaid
flowchart LR
    A[Mechanism Name] --> B[SPECIAL Block<br/>Operator Definitions]
    B --> C[ELIMINATE Block<br/>Ignored Products]
    C --> D[REACTIONS Block<br/>Chemical Reactions]
    D --> E[CONSTANTS Block<br/>Fixed Species Values]
    E --> F[FUNCTIONS Block<br/>Custom Rate Formulas]
```

The **Mechanism Name** block (optional, first non-comment entry) declares a 32-character identifier that becomes the `MECHNAME` parameter in `RXNS_DATA_MODULE.F90`. The **SPECIAL** block defines operators that lump multiple reactions sharing a common rate expression—for example, weighting peroxy radical reactions by species concentration at the start of the integration timestep. The **ELIMINATE** block lists product species to exclude from output, typically intermediates irrelevant to downstream analysis.

The **REACTIONS** block is the core content. Each reaction line contains an optional label, up to three reactants, an equals sign, up to 40 products with stoichiometric coefficients, and a rate constant expression terminated by a semicolon. Rate constants use one of 14 type codes (shown below) that encode Arrhenius parameters, falloff formulations, photolysis references, and custom formulas.

Sources: [mech_cb6r3_ae7_aq.def](CCTM/src/MECHS/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.def#L1-L60), [README.md](UTIL/chemmech/README.md#L200-L350)

## Rate Constant Type Codes

The rate constant format encodes the mathematical expression for computing each reaction's rate as a function of temperature (T), pressure (P), and air number density (M). The table below covers the types used in production CMAQ mechanisms.

| Type | `.def` Expression Syntax | Formula |
|:---:|:---|:---|
| -1 | `# A\<HETEROGENEOUS>` | A × H (heterogeneous rate, computed externally) |
| 0 | `# A\<PHOTOLYSIS>` | A × J (photolysis rate, computed externally) |
| 1 | `# A` | A (constant rate) |
| 2 | `# A^B` | A × (T/300)^B^ |
| 3 | `# A@C` | A × exp(−C/T) |
| 4 | `# A^B@C` | A × (T/300)^B^ × exp(−C/T) |
| 5 | `# A@C*E\<REACTION>` | K × exp(C/T) / A (reverse equilibrium) |
| 6 | `# A*K\<REACTION>` | A × K (reference another reaction's rate) |
| 8 | `%2 # A0@C0&A2@C2&A3@C3` | k₀ + k₃M/(1+k₃/k₂) (Troe falloff) |
| 9 | `%3 # A0@C0&A1@C1` | A₀exp(−C₀/T) + A₁exp(−C₁/T)M |
| 10 | `# A0^B0@C0&A1^B1@C1&N&F` | Lindemann falloff with broadening factor |
| 11 | `# A?OPERATOR` | A × O (SPECIAL block operator) |
| 13 | `%4 # _formula_` | Custom Fortran expression using TEMP, PRES, constants |

Type 13 enables arbitrary Fortran expressions referencing `TEMP` (Kelvin), `PRES` (atm), and constant species concentrations. Type 8 and 10 handle pressure-dependent falloff reactions critical for three-body recombination processes. Types -1 and 0 reference rates computed by external modules (photolysis and heterogeneous chemistry), decoupling those calculations from the gas-phase solver.

Sources: [README.md](UTIL/chemmech/README.md#L290-L340), [mech_cb6r3_ae7_aq.def](CCTM/src/MECHS/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.def#L100-L200), [RXNS_FUNC_MODULE.F90](CCTM/src/MECHS/cb6r3_ae7_aq/RXNS_FUNC_MODULE.F90#L1-L80)

## Species Namelist Format

Species namelists define the four CCTM species groups and their physical properties. The gas-phase namelist (`GC_MECH.nml`) is the most critical, as it establishes the species names, molecular weights, deposition surrogates, wet scavenging coefficients, and phase transfer mappings. Each entry is a comma-delimited record with 15 fields.

The namelist parsing connects mechanism species names (from the `.def` file) to CCTM's `CGRID` index space. When `USE_SPCS_NAMELISTS` is true, CHEMMECH verifies that every species in the mechanism appears in exactly one namelist. The `MAP_CHEMISTRY_SPECIES` function generated into `RXNS_FUNC_MODULE.F90` performs this mapping at CCTM runtime, assigning `CGRID_INDEX`, `SPECIES_TYPE`, and `CONVERT_CONC` flags for each mechanism species.

Sources: [GC_cb6r3_ae7_aq.nml](CCTM/src/MECHS/cb6r3_ae7_aq/GC_cb6r3_ae7_aq.nml#L1-L50), [map_chemistry_spc.F90](UTIL/chemmech/src/map_chemistry_spc.F90#L50-L100)

## Output Module Structure

CHEMMECH generates two Fortran 90 modules that form the mechanism's interface to CCTM. Understanding their structure is essential for debugging solver failures or extending mechanism capabilities.

### RXNS_DATA_MODULE.F90

This module declares all mechanism data as `PARAMETER` constants and allocatable arrays. Key declarations include:

- `MECHNAME` — the mechanism identifier (32 characters)
- `N_GAS_CHEM_SPC` — total gas-phase species count
- `NUMB_MECH_SPC` — total mechanism species count (gas + aerosol + non-reactive)
- `N_ACT_SP` — active species count (determined by ODE solver)
- `NRXNS` — total reaction count
- `GAS_CHEM_SPC()` — gas species name array
- `IRR()` — reactant/product index pointers for each reaction
- `RTDAT()` — rate constant parameters for each reaction
- `KTYPE()` — reaction type code for each reaction

The module also declares reaction category counts (`KTN1` through `KTN7` for types 1–7, plus `NWM` for three-body, `NMPHOT` for photolytic, `MHETERO` for heterogeneous) and pointer arrays that index into the reaction list for each category. This categorization enables the gas-phase solvers to dispatch reactions by type during integration.

### RXNS_FUNC_MODULE.F90

This module contains three public subroutines and the mathematical functions they invoke:

- `CALC_RCONST(TEMP, TEMPOT300, INV_TEMP, CAIR, SUN, ...)` — computes rate constants for all reactions given atmospheric state
- `SPECIAL_RATES(...)` — evaluates SPECIAL block operators using species concentrations at timestep start
- `MAP_CHEMISTRY_SPECIES()` — maps mechanism species to CCTM `CGRID` indices and validates molecular weights

The rate computation functions (`POWER_T02`, `ARRHENUIS_T03`, `ARRHENUIS_T04`, `FALLOFF_T08`, etc.) implement the mathematical formulas from the rate constant type table. Each function receives temperature-derived arguments and returns the rate constant in the appropriate units.

Sources: [RXNS_DATA_MODULE.F90](CCTM/src/MECHS/cb6r3_ae7_aq/RXNS_DATA_MODULE.F90#L1-L100), [RXNS_FUNC_MODULE.F90](CCTM/src/MECHS/cb6r3_ae7_aq/RXNS_FUNC_MODULE.F90#L1-L80)

## Integration with CCTM Build System

The generated modules integrate into the CCTM compilation through the `bldmake` utility and mechanism-specific configuration files. When the CCTM build script (`bldit_cctm.csh`) runs, it reads a `.cfg` file that specifies the `Mechanism` variable, which points to the mechanism subdirectory under `CCTM/src/MECHS/`. The build system copies `RXNS_DATA_MODULE.F90` and `RXNS_FUNC_MODULE.F90` from that directory into the CCTM source tree, where they are compiled alongside the gas-phase solver modules.

```mermaid
flowchart TD
    A[bldit_cctm.csh] --> B[Read .cfg file<br/>Mechanism = cb6r3_ae7_aq]
    B --> C[bldmake generates Makefile]
    C --> D[Copy RXNS_DATA_MODULE.F90<br/>RXNS_FUNC_MODULE.F90 to build dir]
    D --> E[Compile gas solver<br/>SMVGEAR / Rosenbrock / EBI]
    E --> F[Link CCTM.exe]
    F --> G[Runtime: load CSQY_DATA<br/>for photolysis rates]
```

Three critical dependencies must be satisfied for a mechanism to work with CCTM:

1. **Photolysis data**: The `CSQY_DATA_MECH` file containing cross-sections and quantum yields must be generated by `inline_phot_preproc` or `jproc` and made available at runtime.
2. **EBI solver compatibility**: If using the Euler Backward Iterative solver, a mechanism-specific EBI implementation must be generated by `create_ebi`. The Rosenbrock and SMVGEAR solvers work with any mechanism without modification.
3. **Species index consistency**: The species in the namelists must match those referenced in the `.def` file, and the `MAP_CHEMISTRY_SPECIES` mapping must succeed without errors.

Sources: [README.md](CCTM/src/MECHS/README.md#L1-L50), [bldmake.f](UTIL/bldmake/src/bldmake.f#L1-L80), [README.md](UTIL/bldmake/README.md#L1-L10)

## Mechanism Dimension Limits

CHEMMECH enforces hard limits on mechanism complexity through parameters defined in `MECHANISM_PARMS.f`. Exceeding these limits causes array overflow and runtime crashes.

| Parameter | Value | Description |
|:---------|:-----:|:------------|
| `MAXRXNUM` | 2000 | Maximum number of reactions |
| `MAXSPEC` | 700 | Maximum photochemical species |
| `MAXPRODS` | 40 | Maximum products per reaction |
| `MAXRCTNTS` | 3 | Maximum reactants per reaction |
| `MAXPHOTRXNS` | 600 | Maximum photolysis/heterogeneous reactions (types −1, 0) |
| `MAXSPECRXNS` | 600 | Maximum operators in SPECIAL block (type 11) |
| `MAXFUNCTIONS` | 6 × MAXRXNUM | Maximum functions in FUNCTIONS block (type 13) |
| `MAXFALLOFF` | 150 | Maximum pressure-dependent reactions (types 8–10) |
| `MAX3BODIES` | 150 | Maximum reactions using constant species |
| `MAXWRDLEN` | 16 | Maximum species/label character length |
| `MAXCONSTS` | 5 | Maximum constant species (M, O₂, N₂, H₂, CH₄) |

For mechanisms approaching these limits, the `create_ebi` utility has its own dimension constraints documented in its template files. The CRACMM mechanisms currently represent the largest production mechanisms and test these boundaries.

Sources: [README.md](UTIL/chemmech/README.md#L360-L390), [MECHANISM_PARMS.f](UTIL/chemmech/src/MECHANISM_PARMS.f#L1-L50)

## Debugging and Validation

When CHEMMECH execution fails, the error messages typically indicate one of three categories: **parsing errors** (malformed `.def` syntax), **namelist mismatches** (species in `.def` not found in any namelist), or **dimension exceeded** (mechanism exceeds `MECHANISM_PARMS.f` limits). The Makefile includes debug flags (`-O0 -g -check bounds -check uninit`) by default, enabling traceback on crashes.

For elemental balance validation, setting `COMPUTE_DELTA_ATOMS` to true causes CHEMMECH to append reaction-level atom change information to the output mechanism file. This requires either `NAMELISTS_LIST_ATOMS` set to true (reading SMILES strings from namelist trailing comments) or an external `ATOMS_FILE` providing species-to-element breakdowns. The validation catches stoichiometry errors that would otherwise produce unphysical concentration changes.

Sources: [README.md](UTIL/chemmech/README.md#L120-L180), [run_chemmech.csh](UTIL/chemmech/scripts/run_chemmech.csh#L110-L140)

## Next Steps

- For understanding how generated mechanism modules interact with gas-phase solvers, see [Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers)
- For details on available chemical mechanisms and their scientific basis, see [CRACMM](19-cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism) and [CB6, RACM, and SAPRC Mechanisms](20-cb6-racm-and-saprc-mechanisms)
- For creating entirely new mechanisms from scratch, see [Adding and Customizing Chemical Mechanisms](21-adding-and-customizing-chemical-mechanisms)
- For generating EBI solvers compatible with custom mechanisms, see the `create_ebi` utility documentation in [UTIL/create_ebi/README.md](UTIL/create_ebi/README.md)