The **Community Multiscale Air Quality (CMAQ) Modeling System** is an open-source suite of programs developed by the U.S. EPA for conducting air quality simulations. It delivers fast, technically sound estimates of ozone, particulates, toxics, and acid deposition by combining current knowledge in atmospheric science with multi-processor computing techniques. This page provides a high-level introduction to CMAQ's architecture, core components, and the typical modeling workflow.

Sources: [README.md](README.md#L1-L20), [DOCS/Users_Guide/CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L1-L40)

## What is CMAQ?

CMAQ is a three-dimensional Eulerian chemistry transport model designed to simulate the physical and chemical processes affecting air pollutants across spatial scales ranging from urban to hemispheric. Under the Clean Air Act, the EPA uses CMAQ to support the development of National Ambient Air Quality Standards (NAAQS) by modeling how emissions, meteorology, and atmospheric chemistry interact to produce ambient pollutant concentrations.

The system is built on eight foundational design principles: **scientific integrity**, **community development**, **multiscale modeling**, **multi-pollutant design**, **modularity**, **transparency**, **computational efficiency**, and **open-source distribution**. CMAQv5.5 represents nearly three decades of atmospheric modeling research and is distributed freely under an open-source license.

Sources: [DOCS/Users_Guide/CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L42-L98)

## System Architecture

CMAQ is not a single executable but a **pipeline of interconnected programs** that transform raw meteorological and emissions data into air quality predictions. The modeling workflow follows a clear three-stage pattern:

```mermaid
graph TB
    subgraph External Inputs
        WRF[WRF Meteorology Model]
        SMOKE[SMOKE Emissions Processor]
        EPIC[FEST-C/EPIC Agricultural Model]
    end

    subgraph PREP Preprocessors
        MCIP[MCIP Meteorology-Chemistry Interface]
        ICON[ICON Initial Conditions]
        BCON[BCON Boundary Conditions]
        CREATE_OMI[create_omi Photolysis Input]
    end

    subgraph CCTM Core Model
        CCTM[CCTM Chemistry Transport Model]
    end

    subgraph POST Postprocessors
        COMBINE[combine Species Aggregator]
        HR2DAY[hr2day Daily Metrics]
        SITECMP[sitecmp Model Evaluation]
    end

    subgraph UTIL Utilities
        CHEMMECH[chemmech Mechanism Compiler]
        BLDMAKE[bldmake Build System]
    end

    subgraph PYTOOLS Python Tools
        SHP2CMAQ[shp2cmaq Shapefile Converter]
        DMSCHLO[dmschlo Ocean Chemistry Prep]
    end

    WRF --> MCIP
    SMOKE --> CCTM
    EPIC --> CCTM
    MCIP --> CCTM
    ICON --> CCTM
    BCON --> CCTM
    CREATE_OMI --> CCTM
    
    CCTM --> COMBINE
    CCTM --> HR2DAY
    CCTM --> SITECMP
    
    CHEMMECH -.-> CCTM
    BLDMAKE -.-> CCTM
    SHP2CMAQ -.-> CCTM
    DMSCHLO -.-> CCTM

    style CCTM fill:#2d5f8a,stroke:#1a3a5c,color:#fff
    style PREP fill:#e8f4f8,stroke:#2d5f8a
    style POST fill:#f0f8e8,stroke:#4a8c3f
    style UTIL fill:#fff3e0,stroke:#c47a2a
    style PYTOOLS fill:#f3e5f5,stroke:#7b4fa2
```

### Component Responsibilities

| Component | Directory | Purpose |
|-----------|-----------|---------|
| **CCTM** | `CCTM/` | Core 3D chemistry transport model; solves atmospheric transport, chemistry, and deposition equations |
| **MCIP** | `PREP/mcip/` | Converts WRF/MM5 meteorological output into CMAQ-compatible I/O API format |
| **ICON** | `PREP/icon/` | Generates chemical initial conditions from vertical profiles or previous CCTM output |
| **BCON** | `PREP/bcon/` | Generates lateral chemical boundary conditions for the simulation domain |
| **combine** | `POST/combine/` | Aggregates and transforms raw CCTM output into analysis-ready variables |
| **sitecmp** | `POST/sitecmp/` | Compares model output against observed monitoring data for evaluation |
| **chemmech** | `UTIL/chemmech/` | Compiles chemical mechanism definitions into solver-ready source code |
| **shp2cmaq** | `PYTOOLS/shp2cmaq/` | Converts GIS shapefiles into gridded netCDF masks for regional emissions control |

Sources: [PREP/README.md](PREP/README.md#L1-L15), [POST/README.md](POST/README.md#L1-L24), [UTIL/README.md](UTIL/README.md#L1-L15), [PYTOOLS/README.md](PYTOOLS/README.md#L1-L23), [DOCS/Users_Guide/CMAQ_UG_ch02_program_structure.md](DOCS/Users_Guide/CMAQ_UG_ch02_program_structure.md#L1-L51)

## CCTM Internal Structure

The Chemistry Transport Model (CCTM) is the computational heart of CMAQ. Its source code is organized into modular subdirectories, each responsible for a specific atmospheric process:

```mermaid
graph LR
    subgraph Core Driver
        DRIVER[driver]
    end
    
    subgraph Transport
        HADV[hadv Horizontal Advection]
        VADV[vadv Vertical Advection]
        HDIFF[hdiff Horizontal Diffusion]
        VDIFF[vdiff Vertical Diffusion]
    end
    
    subgraph Chemistry
        GAS[gas Gas-Phase Chemistry]
        AERO[aero Aerosol Dynamics]
        CLOUD[cloud Cloud Processes]
        PHOT[phot Photolysis]
    end
    
    subgraph Exchange
        DEPV[depv Dry Deposition]
        EMIS[emis Emissions]
        BIOG[biog Biogenic Emissions]
    end
    
    subgraph Diagnostics
        ISAM[isam Source Apportionment]
        DDM3D[ddm3d Sensitivity Analysis]
        PROCAN[procan Process Analysis]
        STM[stm Sulfur Tracking]
    end
    
    subgraph Infrastructure
        PARIO[pario I/O Operations]
        GRID[grid Grid Management]
        INIT[init Initialization]
        MECHS[mechs Chemical Mechanisms]
    end
    
    DRIVER --> HADV
    DRIVER --> VADV
    DRIVER --> HDIFF
    DRIVER --> VDIFF
    DRIVER --> GAS
    DRIVER --> AERO
    DRIVER --> CLOUD
    DRIVER --> PHOT
    DRIVER --> DEPV
    DRIVER --> EMIS
    DRIVER --> ISAM
    DRIVER --> DDM3D
    DRIVER --> PROCAN
    DRIVER --> STM
    DRIVER --> PARIO
    DRIVER --> GRID
    DRIVER --> INIT
```

### Key CCTM Modules

| Module Category | Subdirectories | Description |
|----------------|----------------|-------------|
| **Numerical Transport** | `hadv`, `vadv`, `hdiff`, `vdiff` | Solve advection and diffusion equations for horizontal and vertical pollutant movement |
| **Gas-Phase Chemistry** | `gas`, `mechs` | Chemical solvers (EBI, etc.) and mechanism definitions (CB6, CRACMM, RACM, SAPRC) |
| **Aerosol Science** | `aero` | Aerosol dynamics, thermodynamics, and size distribution calculations |
| **Cloud/Aqueous Chemistry** | `cloud` | In-cloud scavenging, wet deposition, and aqueous-phase reactions |
| **Photolysis** | `phot` | Calculation of photolysis rates with inline or tabular methods |
| **Deposition** | `depv` | M3DRY and STAGE dry deposition schemes |
| **Emissions Processing** | `emis`, `biog` | Inline emissions processing, biogenic emissions (BEIS, MEGAN) |
| **Source Apportionment** | `isam`, `ddm3d`, `stm` | ISAM, DDM-3D, and Sulfur Tracking diagnostic models |
| **Process Analysis** | `procan`, `diag` | Integrated Process Rates (IPR), Integrated Reaction Rates (IRR), Budget Tool |
| **Coupled Modeling** | `couple`, `twoway` | WRF-CMAQ and MPAS-CMAQ two-way coupling interfaces |
| **Parallel I/O** | `pario`, `cio` | netCDF and I/O API input/output operations |
| **Grid & Initialization** | `grid`, `init`, `spcs` | Grid setup, species management, and model initialization |

Sources: [CCTM/README.md](CCTM/README.md#L1-L22), [CCTM/src](CCTM/src)

## Chemical Mechanisms

CMAQ supports multiple chemical mechanisms that define the species and reactions simulated during a run. The mechanism is selected at **compile time**, not runtime, which means each CMAQ executable is built for a specific mechanism configuration.

| Mechanism | Full Name | Primary Use Case |
|-----------|-----------|------------------|
| **CRACMMv2** | Community Regional Atmospheric Chemistry Multiphase Mechanism v2 | Default mechanism; comprehensive organic chemistry with updated formaldehyde pathways |
| **CB6r5** | Carbon Bond Mechanism 6 revision 5 | Regulatory applications; well-established ozone and PM chemistry |
| **CB6r5_HAP** | CB6 with Hazardous Air Pollutants | Toxic air pollutant tracking alongside criteria pollutants |
| **CB6r5_Marine** | CB6 with Marine Halogen Chemistry | Coastal and marine environments with halogen chemistry |
| **RACM** | Regional Atmospheric Chemistry Mechanism | European and international applications |
| **SAPRC07TC** | State Air Pollution Research Center mechanism | California and western U.S. applications |

Sources: [DOCS/Users_Guide/CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L100-L120), [DOCS/Release_Notes/README.md](DOCS/Release_Notes/README.md#L1-L50)

## Instrumented Models and Diagnostics

Beyond standard concentration output, CMAQ can be compiled with **diagnostic instrumentation** to provide deeper insights into model behavior:

| Diagnostic Tool | Compile Flag | Output Purpose |
|----------------|--------------|----------------|
| **ISAM** | `isam` | Source apportionment for ozone and PM precursors |
| **DDM-3D** | `hddm` | Sensitivity analysis (first and second order) |
| **STM** | `stm` | Sulfur production tracking from gas/aqueous chemistry |
| **IPR/IRR** | `proc_icon`, `proc_anal` | Process and reaction rate breakdowns |
| **Budget Tool** | Runtime option | Domain-wide mass balance summaries |
| **ELMO** | `elmo` | Direct output of aggregated variables (PM₂.₅ mass, aerosol properties) |

Sources: [DOCS/Users_Guide/CMAQ_UG_ch01_overview.md](DOCS/Users_Guide/CMAQ_UG_ch01_overview.md#L122-L160)

## Technology Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| **Language** | Fortran 90/95 | Primary language for CCTM, PREP, POST, and UTIL |
| **Python** | Python 3.6+ | Used for PYTOOLS (shp2cmaq, dmschlo) |
| **Parallel Computing** | MPI (MPICH or OpenMPI) | Domain decomposition for multi-processor execution |
| **I/O Layer** | I/O API + netCDF | Standardized file format for all model inputs/outputs |
| **Build System** | Custom Makefile generator (`bldmake`) | Generated via `config_cmaq.csh` configuration script |
| **Operating System** | Linux | Primary supported platform; configured for Red Hat environments |
| **Compilers** | Intel (ifort), GNU (gfortran), PGI (nvfortran) | Selected via `config_cmaq.csh` at build time |

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L100), [README.md](README.md#L80-L104)

## Repository Structure at a Glance

```
CMAQ/
├── CCTM/              # Core Chemistry Transport Model
│   ├── scripts/       # Build and run scripts (bldit.cctm, run.cctm)
│   └── src/           # 32+ science module directories
├── PREP/              # Preprocessing tools
│   ├── bcon/          # Boundary condition preparation
│   ├── icon/          # Initial condition preparation
│   ├── mcip/          # Meteorology preprocessing
│   └── create_omi/    # Photolysis input generation
├── POST/              # Postprocessing and evaluation tools
│   ├── combine/       # Species aggregation
│   ├── hr2day/        # Hourly-to-daily conversion
│   └── sitecmp/       # Model-observation comparison
├── UTIL/              # Developer utilities
│   ├── bldmake/       # Makefile generation
│   ├── chemmech/      # Chemical mechanism compilation
│   └── jproc/         # Photolysis rate table generation
├── PYTOOLS/           # Python-based tools
│   ├── shp2cmaq/      # GIS shapefile conversion
│   └── dmschlo/       # Ocean chemistry preprocessing
├── DOCS/              # User's Guide, Developer's Guide, Release Notes
└── config_cmaq.csh    # Master configuration script
```

Sources: [README.md](README.md#L60-L80)

## Getting Started: Recommended Reading Path

For developers new to CMAQ, follow this progression through the documentation catalog:

1. **Start here**: Continue to [Quick Start](2-quick-start) for a hands-on introduction
2. **Understand requirements**: Read [Hardware and Software Prerequisites](3-hardware-and-software-prerequisites) to prepare your compute environment
3. **Learn the build system**: Study [Compiler Configuration and Build System](4-compiler-configuration-and-build-system) to understand compilation
4. **Run a tutorial**: Follow the [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough) for your first simulation
5. **Dive deeper**: Explore the [CMAQ Modeling System Overview](9-cmaq-modeling-system-overview) for architectural details

| Your Goal | Recommended Next Page |
|-----------|----------------------|
| Install and compile CMAQ | [Hardware and Software Prerequisites](3-hardware-and-software-prerequisites) → [Compiler Configuration and Build System](4-compiler-configuration-and-build-system) |
| Run a test case | [Quick Start](2-quick-start) → [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough) |
| Understand model inputs | [Model Input Data and Test Cases](7-model-input-data-and-test-cases) |
| Explore the science modules | [CMAQ Modeling System Overview](9-cmaq-modeling-system-overview) → [Preprocessor Pipeline](10-preprocessor-pipeline-mcip-icon-bcon) |
| Contribute code | [Version Control and Contribution Workflow](31-version-control-and-contribution-workflow) → [Code Management and Style Guidelines](32-code-management-and-style-guidelines) |