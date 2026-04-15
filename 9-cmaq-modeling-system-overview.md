The Community Multiscale Air Quality (CMAQ) modeling system is a comprehensive, open-source suite of programs developed by the U.S. EPA's Office of Research and Development for conducting air quality simulations. It delivers fast, technically sound estimates of ozone, particulates, toxics, and acid deposition by combining current knowledge in atmospheric science with multi-processor computing techniques. The current release, CMAQv5.5, represents nearly three decades of continuous development and peer-reviewed research.

Sources: [README.md](README.md#L1-L15), [CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L14-L21)

## System Architecture at a Glance

CMAQ is designed around a modular architecture where each component handles a distinct phase of the air quality simulation workflow. The system is organized into five primary directories, each encapsulating a functional layer of the modeling pipeline:

```
CMAQ/
├── PREP/     ── Data Preprocessors (MCIP, ICON, BCON, create_omi)
├── CCTM/     ── Core Chemistry Transport Model (the 3D-CTM engine)
├── POST/     ── Postprocessing Tools (combine, sitecmp, hr2day, calc_tmetric)
├── UTIL/     ── Developer Utilities (bldmake, chemmech, jproc, create_ebi)
└── PYTOOLS/  ── Python Tools (dmschlo, shp2cmaq)
```

Sources: [README.md](README.md#L65-L73), [PREP/README.md](PREP/README.md#L1-L15), [POST/README.md](POST/README.md#L1-L24), [UTIL/README.md](UTIL/README.md#L1-L15)

The following diagram illustrates the data flow through the CMAQ system, from external inputs through the core simulation to evaluation outputs:

```mermaid
flowchart LR
    WRF["WRF / MM5\nMeteorology"] --> MCIP
    SMOKE["SMOKE\nEmissions"] --> INLINE
    ICON_I["ICON\nInitial Conditions"] --> CCTM
    BCON_I["BCON\nBoundary Conditions"] --> CCTM
    OMI["create_omi\nOMI Data"] --> INLINE

    MCIP["MCIP\nMeteorology-Chemistry\nInterface Processor"] --> CCTM
    INLINE["Inline Emissions\n& Photolysis"] --> CCTM

    CCTM["CCTM\nChemistry Transport Model"] --> COMBINE
    CCTM --> SITECMP
    CCTM --> HR2DAY
    CCTM --> CALCT

    COMBINE["combine\nSpecies Aggregation"] --> EVAL["Model\nEvaluation"]
    SITECMP["sitecmp\nObservation Comparison"] --> EVAL
    HR2DAY["hr2day\nDaily Metrics"] --> EVAL
    CALCT["calc_tmetric\nTemporal Aggregation"] --> EVAL

    style CCTM fill:#1a5276,color:#fff
    style MCIP fill:#2980b9,color:#fff
    style INLINE fill:#2980b9,color:#fff
```

Sources: [CMAQ_UG_ch02_program_structure.md](DOCS/Users_Guide/CMAQ_UG_ch02_program_structure.md#L10-L23)

## Core Program Components

### CCTM — Chemistry Transport Model

The CCTM is the Eulerian core of CMAQ, solving the atmospheric mass conservation equation on a three-dimensional grid. It receives meteorological fields from MCIP, initial conditions from ICON, boundary conditions from BCON, and optionally processes emissions and photolysis rates inline. All science configuration options — chemical mechanism, deposition scheme, transport algorithms — are selected at compile time through the build script (`bldit_cctm.csh`). The model grid geometry and vertical layer structure are defined at runtime via environment variables.

Sources: [CCTM/README.md](CCTM/README.md#L1-L14), [CCTM/src/driver/cmaq_main.F](CCTM/src/driver/cmaq_main.F#L30-L98)

### PREP — Preprocessing Tools

The preprocessing suite transforms raw external data into CMAQ-compatible I/O API formatted files:

| Tool | Purpose | Input | Output |
|------|---------|-------|--------|
| **MCIP** | Meteorology-Chemistry Interface Processor | WRF-ARW or MM5 output | Gridded meteorological fields |
| **ICON** | Initial Conditions | ASCII profiles or prior CONC file | IC file for CCTM start |
| **BCON** | Boundary Conditions | ASCII profiles or prior CONC file | BC file for lateral boundaries |
| **create_omi** | OMI satellite data | OMI retrievals | Inline photolysis input |
| **dmschlo** | DMS/halogen prep | Ocean data | OCEAN file for DMS chemistry |
| **shp2cmaq** | GIS shapefile converter | ESRI shapefiles | Gridded netCDF mask for DESID/ISAM |

Sources: [PREP/README.md](PREP/README.md#L7-L14)

### POST — Postprocessing Tools

Postprocessing utilities aggregate, transform, and evaluate CCTM output:

| Tool | Purpose |
|------|---------|
| **combine** | Merge species from raw output or WRF files into new I/O API files; transform variables to match monitoring network quantities |
| **sitecmp** | Compare CMAQ concentrations with observed datasets, producing CSV output |
| **sitecmp_dailyo3** | Compare daily ozone metrics (e.g., daily max 8-hr average) between model and observations |
| **hr2day** | Compute daily values (sum, max 8-hr avg) from hourly output using GMT or LST |
| **calc_tmetric** | Create temporally averaged or summed gridded files from time-dependent I/O API inputs |
| **writesite** | Extract species concentrations at defined monitoring site locations into CSV |

Sources: [POST/README.md](POST/README.md#L8-L14)

### UTIL — Developer Utilities

These tools support model development and customization:

| Tool | Purpose |
|------|---------|
| **bldmake** | Makefile generator and model builder |
| **chemmech** | Chemical mechanism compiler — generates mechanism input files from definition files |
| **create_ebi** | Generates EBI chemistry solver source code for custom mechanisms |
| **jproc** | Computes daily clear-sky photolysis rate lookup tables for the tabular method |
| **inline_phot_preproc** | Creates photolysis reaction parameter tables for inline photolysis |
| **nml** | Converts chemmech CSV output to namelist files required by CMAQ programs |

Sources: [UTIL/README.md](UTIL/README.md#L5-L14)

## CCTM Internal Structure

The CCTM source code is organized into process-specific modules, each implementing a distinct physical or chemical transformation. This modular design enables independent development and selective compilation of science options:

```
CCTM/src/
├── driver/      ── Main program loop (cmaq_main.F, driver.F, sciproc.F)
├── gas/         ── Gas-phase chemistry solvers (EBI, RADAU, etc.)
├── aero/        ── Aerosol dynamics and thermodynamics (ISORROPIA, etc.)
├── cloud/       ── Cloud processes and aqueous chemistry
├── hadv/        ── Horizontal advection (PPM, YAMO, WENO schemes)
├── vadv/        ── Vertical advection
├── hdiff/       ── Horizontal diffusion
├── vdiff/       ── Vertical diffusion and dry deposition
├── depv/        ── Dry deposition (M3DRY, STAGE schemes)
├── phot/        ── Photolysis rate calculations
├── emis/        ── Inline emissions processing (BEIS, MEGAN, DESID)
├── init/        ── Model initialization
├── grid/        ── Grid domain definitions
├── par/         ── Parameterizations
├── pario/       ── Parallel I/O
├── cio/         ── Centralized I/O
├── couple/      ── WRF-CMAQ two-way coupling
├── ddm3d/       ── Decoupled Direct Method (sensitivity analysis)
├── isam/        ── Integrated Source Apportionment Method
├── stm/         ── Sulfur Tracking Model
├── procan/      ── Process Analysis (IPR, IRR, Budget)
├── biog/        ── Biogenic emissions
├── plrise/      ── Plume rise calculations
├── pv_o3/       ── Potential vorticity stratospheric O₃ scaling
├── reactive_tracers/ ── Reactive tracer support
├── MECHS/       ── Chemical mechanism definitions (CB6, CRACMM, RACM, SAPRC)
└── ...
```

Sources: [CCTM/src/driver/cmaq_main.F](CCTM/src/driver/cmaq_main.F#L30-L98), [CCTM/README.md](CCTM/README.md#L1-L22)

## Science Process Sequencing

The CCTM executes each model time step using **operator splitting**, where individual physical and chemical processes are computed sequentially rather than simultaneously. The science process loop in `SCIPROC` follows this fixed ordering:

```mermaid
flowchart TD
    VDIFF["1. VDIFF\nVertical Diffusion +\nDry Deposition + Emissions"] --> COUPLE
    COUPLE["2. COUPLE\nAerosol unit conversion\nfor transport"] --> HADV
    HADV["3. HADV\nHorizontal Advection"] --> ZADV
    ZADV["4. ZADV\nVertical Advection"] --> HDIFF
    HDIFF["5. HDIFF\nHorizontal Diffusion"] --> DECOUPLE
    DECOUPLE["6. DECOUPLE\nReverse unit conversion"] --> PHOT
    PHOT["7. PHOT\nPhotolysis Rates"] --> CLDPROC
    CLDPROC["8. CLDPROC\nCloud Scavenging\n& Aqueous Chemistry"] --> CHEM
    CHEM["9. CHEM\nGas & Particle-Phase\nChemistry"] --> PVO3
    PVO3["10. PVO3 (optional)\nStratospheric O₃\nScaling"] --> AERO
    AERO["11. AERO\nAerosol Microphysics\n& Thermodynamics"] --> NEXTIME["Advance Time"]

    style CHEM fill:#e74c3c,color:#fff
    style AERO fill:#e67e22,color:#fff
    style VDIFF fill:#2ecc71,color:#fff
    style PHOT fill:#f39c12,color:#fff
```

This symmetric operator-splitting scheme places chemistry at the center of the sequence, which has been shown to reduce splitting errors compared to purely sequential ordering. The VDIFF step also handles inline emissions processing when enabled.

Sources: [sciproc.F](CCTM/src/driver/sciproc.F#L230-L334), [CMAQ_UG_ch02_program_structure.md](DOCS/Users_Guide/CMAQ_UG_ch02_program_structure.md#L10-L17)

## Build System and Compilation

CMAQ uses a Tcl/Tk-based configuration script (`config_cmaq.csh`) that sets compiler-specific flags and library paths for three supported compiler families:

| Compiler | Fortran | C | Standard Optimization Flags |
|----------|---------|---|---------------------------|
| **Intel** | `mpiifort` | `icc` | `-O3 -fno-alias -mp1 -fp-model source -xHost` |
| **PGI** | `mpifort` | `pgcc` | `-O3` |
| **GCC** | `mpifort` | `gcc` | `-O3 -funroll-loops -ftree-vectorize` |

The build process requires three external libraries: **I/O API** (Models-3 I/O Application Programming Interface), **netCDF** (C and Fortran), and **MPI** for parallel execution. Library paths are configured through environment variables (`IOAPI_INCL_DIR`, `IOAPI_LIB_DIR`, `NETCDF_LIB_DIR`, etc.) and validated during the configuration step before compilation proceeds.

Each CMAQ component has its own build script (e.g., `bldit_cctm.csh`, `bldit_mech.csh`) that sources `config_cmaq.csh` to establish the compilation environment. The chemical mechanism is compiled separately via `bldit_mech.csh`, which invokes the `chemmech` utility to generate mechanism-specific Fortran modules from CSV definition files.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L250), [UTIL/README.md](UTIL/README.md#L5-L14)

## Instrumented Models and Diagnostics

Beyond standard concentration and deposition outputs, CMAQ can be instrumented at compile time to produce diagnostic information for research and policy analysis:

| Instrumented Model | Compile Flag | Purpose |
|-------------------|-------------|---------|
| **CMAQ-ISAM** | `isam` | Source apportionment for ozone and PM precursors |
| **CMAQ-DDM-3D** | `sens` | Sensitivity analysis via the Decoupled Direct Method |
| **STM** | Runtime variable | Sulfur tracking from gas and aqueous reactions |
| **Process Analysis** | Runtime flags (LIPR, LIRR) | Per-process and per-reaction rate diagnostics |
| **ELMO** | Runtime variable | Explicit and lumped model output (PM₂.₅ mass, OA properties) |

Note that DDM-3D is not compatible with the STAGE deposition model in CMAQv5.5.

Sources: [CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L54-L64), [CCTM/README.md](CCTM/README.md#L9), [CMAQ_UG_ch10_HDDM-3D.md](DOCS/Users_Guide/CMAQ_UG_ch10_HDDM-3D.md)

## Coupled Modeling Modes

CMAQ supports two coupled modeling configurations that extend beyond the standard offline operation:

- **WRF-CMAQ Two-Way Coupling**: CMAQ feeds aerosol direct and indirect effects back to WRF, enabling fully coupled meteorology-chemistry simulations. Compatible with WRF versions 4.4–4.5.1.
- **MPAS-CMAQ**: A global configuration coupling CMAQ with the Model for Prediction Across Scales – Atmosphere (MPAS-A), supporting global domains with seamless regional resolution refinement.

Sources: [README.md](README.md#L41-L43), [CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L70-L71)

## Key Design Principles

CMAQ was designed under eight guiding principles that shape its architecture and development philosophy:

1. **Scientific Integrity** — Regular peer review of all science modules
2. **Community Development** — Open-source design encouraging external contributions
3. **Multiscale Modeling** — Configurations from urban (~1 km) to hemispheric (~100 km)
4. **Multi-pollutant Design** — Integrated treatment of coupled pollutants in single simulations
5. **Modularity** — Flexible science module selection at compile time
6. **Transparency** — Source-code-level understanding of all formulations
7. **Computational Efficiency** — MPI parallelization for production-scale simulations
8. **Open-Source Distribution** — No-cost availability under the open-source license

Sources: [CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L34-L43)

## Next Steps in Your CMAQ Journey

Based on the catalog structure, the following pages provide the most natural continuation from this overview:

- **[Preprocessor Pipeline (MCIP, ICON, BCON)](10-preprocessor-pipeline-mcip-icon-bcon)** — Detailed walkthrough of data preparation workflows
- **[CCTM Source Code Organization](9-cctm-source-code-organization)** — Deeper examination of the CCTM module structure and data flow
- **[Running Your First Simulation](6-benchmark-tutorial-walkthrough)** — Step-by-step benchmark tutorial with test case data
- **[Chemical Mechanism Compilation Workflow](12-chemical-mechanism-compilation-workflow)** — Understanding how mechanisms are compiled into the executable