# CMAQ Wiki

> A comprehensive, open-source documentation wiki for the **Community Multiscale Air Quality (CMAQ)** Modeling System.

[![CMAQ v5.5](https://img.shields.io/badge/CMAQ-v5.5-blue.svg)](https://github.com/USEPA/CMAQ)
[![EPA](https://img.shields.io/badge/Developed%20by-EPA-green.svg)](https://www.epa.gov/cmaq)
[![Open Source](https://img.shields.io/badge/License-Open%20Source-orange.svg)](https://github.com/USEPA/CMAQ)

---

## What is CMAQ?

The **Community Multiscale Air Quality (CMAQ)** Modeling System is an open-source suite of programs developed by the U.S. Environmental Protection Agency for conducting atmospheric simulations. CMAQ estimates ozone, particulate matter, toxics, and acid deposition by combining atmospheric science with multi-processor computing techniques.

Under the Clean Air Act, the EPA uses CMAQ to support National Ambient Air Quality Standards (NAAQS) development by modeling how emissions, meteorology, and atmospheric chemistry interact to produce ambient pollutant concentrations.

### Key Features

- ✅ **Multiscale modeling** — Urban to hemispheric spatial scales
- ✅ **Multi-pollutant design** — Ozone, PM₂.₅, toxics, acid deposition
- ✅ **Modular architecture** — Independent preprocessors, core model, and postprocessors
- ✅ **Multiple chemical mechanisms** — CRACMM, CB6, RACM, SAPRC, and more
- ✅ **Diagnostic tools** — ISAM, DDM-3D, STM, Process Analysis (IPR/IRR)
- ✅ **Coupled systems** — WRF-CMAQ and MPAS-CMAQ two-way coupling
- ✅ **Open source** — Freely distributed under open-source licensing

---

## About This Wiki

This wiki provides complete documentation for the CMAQ modeling system, covering everything from beginner quick-start guides to advanced developer resources. It is structured as a linear catalog of 33+ markdown pages organized by topic and difficulty level.

### Documentation Structure

| Section | Level | Topics |
|---------|-------|--------|
| **Get Started** | Beginner | Overview, Quick Start, Prerequisites, Build System, Tutorials |
| **Deep Dive** | Intermediate → Advanced | Architecture, Preprocessors, Postprocessors, Science Modules |
| **Chemical Mechanisms** | Advanced | CRACMM, CB6, RACM, SAPRC, Mechanism Customization |
| **Diagnostics** | Advanced | ISAM, DDM-3D, STM, Process Analysis |
| **Coupled Systems** | Advanced | WRF-CMAQ, MPAS-CMAQ |
| **Emissions Processing** | Intermediate | Inline processing, Biogenic, Lightning, Marine, DESID |
| **Developer Resources** | Intermediate → Advanced | Git workflow, Code style, Performance optimization |

See [`wiki.json`](wiki.json) for the complete page index.

---

## Quick Navigation

### I want to...

| Goal | Start Here |
|------|-----------|
| Install and compile CMAQ | [Hardware and Software Prerequisites](3-hardware-and-software-prerequisites.md) |
| Run my first simulation | [Quick Start](2-quick-start.md) → [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough.md) |
| Understand the CMAQ architecture | [CMAQ Modeling System Overview](9-cmaq-modeling-system-overview.md) |
| Learn about chemical mechanisms | [CRACMM](19-cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism.md) or [CB6/RACM/SAPRC](20-cb6-racm-and-saprc-mechanisms.md) |
| Use diagnostic tools (ISAM/DDM) | [ISAM](22-integrated-source-apportionment-method-isam.md) / [DDM-3D](23-decoupled-direct-method-ddm-3d.md) |
| Contribute to CMAQ development | [Contribution Workflow](31-version-control-and-contribution-workflow.md) |

---

## CMAQ Architecture at a Glance

CMAQ is a **pipeline of interconnected programs** that transform meteorological and emissions data into air quality predictions:

```
External Inputs
    ├── WRF (Weather Research & Forecasting Model)
    ├── SMOKE (Emissions Processor)
    └── EPIC/FEST-C (Agricultural Model)
            ↓
PREP Preprocessors
    ├── MCIP — Meteorology-Chemistry Interface
    ├── ICON — Initial Conditions
    ├── BCON — Boundary Conditions
    └── CREATE_OMI — Photolysis Input
            ↓
CCTM Core Chemistry Transport Model
    ├── Transport (advection, diffusion)
    ├── Chemistry (gas-phase, aerosols, clouds)
    ├── Deposition (dry, wet)
    └── Emissions (inline, biogenic)
            ↓
POST Postprocessors
    ├── combine — Species Aggregation
    ├── hr2day — Daily Metrics
    └── sitecmp — Model Evaluation
```

### Core Components

| Component | Directory | Purpose |
|-----------|-----------|---------|
| **CCTM** | `CCTM/` | Core 3D chemistry transport model |
| **MCIP** | `PREP/mcip/` | Converts WRF meteorology to CMAQ format |
| **ICON** | `PREP/icon/` | Generates chemical initial conditions |
| **BCON** | `PREP/bcon/` | Generates lateral boundary conditions |
| **combine** | `POST/combine/` | Aggregates CCTM output |
| **chemmech** | `UTIL/chemmech/` | Compiles chemical mechanisms |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| **Primary Language** | Fortran 90/95 (CCTM, PREP, POST, UTIL) |
| **Scripting** | C Shell (build/run scripts), Python 3.6+ (PYTOOLS) |
| **Parallel Computing** | MPI (MPICH, OpenMPI) — domain decomposition |
| **I/O Format** | I/O API + netCDF |
| **Build System** | Custom Makefile generator (`bldmake`) via `config_cmaq.csh` |
| **Platform** | Linux (Red Hat family recommended) |
| **Compilers** | Intel ifort, GNU gfortran, PGI nvfortran |

---

## Getting Started (in 5 minutes)

### 1. Clone the source repository

```bash
git clone -b main https://github.com/USEPA/CMAQ.git CMAQ_REPO
cd CMAQ_REPO
```

### 2. Install required libraries

You need MPI, netCDF (C + Fortran), and I/O API v3.2 compiled with the same Fortran compiler.

### 3. Configure and build

```bash
# Source the configuration script for your compiler
source config_cmaq.csh intel    # or: gcc, pgi

# Build CCTM
cd CCTM/scripts
cp bldit_cctm.csh bldit_cctm_myrun.csh
# Edit bldit_cctm_myrun.csh to set mechanism and build options
source bldit_cctm_myrun.csh intel |& tee build_cctm.log
```

### 4. Run the benchmark test

```bash
# Download benchmark data from CMAS Data Warehouse
cd $CMAQ_DATA
wget https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/CMAQv5.5_2018_12NE3_Benchmark_cracmm2_stage_2Day_Input.tar.gz
tar xvzf CMAQv5.5_2018_12NE3_Benchmark_cracmm2_stage_2Day_Input.tar.gz

# Run the simulation
cd $CMAQ_HOME/CCTM/scripts
cp run_cctm_Bench_2018_12NE3_CRACMM2.csh run_cctm_myrun.csh
source run_cctm_myrun.csh |& tee run_cctm.log
```

For detailed step-by-step instructions, see the [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough.md).

---

## Wiki Page Catalog

### Get Started

| # | Title | Level |
|---|-------|-------|
| [1](1-overview.md) | Overview | Beginner |
| [2](2-quick-start.md) | Quick Start | Beginner |
| [3](3-hardware-and-software-prerequisites.md) | Hardware and Software Prerequisites | Beginner |
| [4](4-compiler-configuration-and-build-system.md) | Compiler Configuration and Build System | Beginner |
| [5](5-library-dependencies-i-o-api-netcdf-mpi.md) | Library Dependencies (I/O API, netCDF, MPI) | Beginner |
| [6](6-benchmark-tutorial-walkthrough.md) | Benchmark Tutorial Walkthrough | Beginner |
| [7](7-model-input-data-and-test-cases.md) | Model Input Data and Test Cases | Intermediate |
| [8](8-execution-scripts-and-runtime-parameters.md) | Execution Scripts and Runtime Parameters | Intermediate |
| [9](9-cmaq-modeling-system-overview.md) | CMAQ Modeling System Overview | Intermediate |

### Core Science & Architecture

| # | Title | Level |
|---|-------|-------|
| [10](10-preprocessor-pipeline-mcip-icon-bcon.md) | Preprocessor Pipeline (MCIP, ICON, BCON) | Intermediate |
| [11](11-postprocessing-and-model-evaluation-tools.md) | Postprocessing and Model Evaluation Tools | Intermediate |
| [12](12-chemical-mechanism-compilation-workflow.md) | Chemical Mechanism Compilation Workflow | Intermediate |
| [13](13-gas-phase-chemistry-solvers.md) | Gas-Phase Chemistry Solvers | Advanced |
| [14](14-aerosol-dynamics-and-thermodynamics.md) | Aerosol Dynamics and Thermodynamics | Advanced |
| [15](15-cloud-processes-and-aqueous-chemistry.md) | Cloud Processes and Aqueous Chemistry | Advanced |
| [16](16-atmospheric-transport-advection-and-diffusion.md) | Atmospheric Transport (Advection and Diffusion) | Advanced |
| [17](17-dry-deposition-and-air-surface-exchange.md) | Dry Deposition and Air-Surface Exchange | Advanced |
| [18](18-photolysis-rate-calculations.md) | Photolysis Rate Calculations | Advanced |

### Chemical Mechanisms

| # | Title | Level |
|---|-------|-------|
| [19](19-cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism.md) | CRACMM (Community Regional Atmospheric Chemistry Multiphase Mechanism) | Advanced |
| [20](20-cb6-racm-and-saprc-mechanisms.md) | CB6, RACM, and SAPRC Mechanisms | Advanced |
| [21](21-adding-and-customizing-chemical-mechanisms.md) | Adding and Customizing Chemical Mechanisms | Intermediate |

### Diagnostic & Source Apportionment Tools

| # | Title | Level |
|---|-------|-------|
| [22](22-integrated-source-apportionment-method-isam.md) | Integrated Source Apportionment Method (ISAM) | Advanced |
| [23](23-decoupled-direct-method-ddm-3d.md) | Decoupled Direct Method (DDM-3D) | Advanced |
| [24](24-sulfur-tracking-model-stm.md) | Sulfur Tracking Model (STM) | Advanced |
| [25](25-process-analysis-ipr-irr-budget-tool.md) | Process Analysis (IPR, IRR, Budget Tool) | Intermediate |

### Coupled Modeling Systems

| # | Title | Level |
|---|-------|-------|
| [26](26-wrf-cmaq-two-way-coupling.md) | WRF-CMAQ Two-Way Coupling | Advanced |
| [27](27-mpas-cmaq-global-simulations.md) | MPAS-CMAQ Global Simulations | Advanced |

### Emissions Processing

| # | Title | Level |
|---|-------|-------|
| [28](28-inline-emissions-processing.md) | Inline Emissions Processing | Intermediate |
| [29](29-biogenic-lightning-and-marine-emissions.md) | Biogenic, Lightning, and Marine Emissions | Intermediate |
| [30](30-emission-control-and-scaling-desid.md) | Emission Control and Scaling (DESID) | Intermediate |

### Developer Resources

| # | Title | Level |
|---|-------|-------|
| [31](31-version-control-and-contribution-workflow.md) | Version Control and Contribution Workflow | Intermediate |
| [32](32-code-management-and-style-guidelines.md) | Code Management and Style Guidelines | Intermediate |
| [33](33-parallel-implementation-and-performance-optimization.md) | Parallel Implementation and Performance Optimization | Advanced |

---

## Contributing

This wiki is a living document that evolves alongside the CMAQ codebase. Contributions are welcome!

### How to Contribute

1. **Report issues** — Found a typo, outdated information, or unclear explanation? Open an issue describing the problem.
2. **Suggest improvements** — Have ideas for new pages or restructuring? Start a discussion.
3. **Submit pull requests** — Found a fix you can make yourself? Fork, edit, and submit a PR.

### Contribution Guidelines

- Follow the existing page naming convention: `NN-topic-description.md` where `NN` is the sequential page number.
- Keep the **Why:** and **How to apply:** structure for feedback and project memories (see project memory conventions).
- Use the existing markdown style and formatting patterns.
- Cross-reference related pages using relative links.
- Ensure all technical content is accurate and up-to-date with the current CMAQ release (v5.5).

For details on contributing to the CMAQ codebase itself, see:
- [Version Control and Contribution Workflow](31-version-control-and-contribution-workflow.md)
- [Code Management and Style Guidelines](32-code-management-and-style-guidelines.md)

---

## License

This documentation wiki is distributed under the same open-source terms as the CMAQ modeling system. See the [CMAQ repository](https://github.com/USEPA/CMAQ) for license details.

CMAQ is developed and maintained by the U.S. Environmental Protection Agency (EPA) and is freely available for research, regulatory applications, and educational use.

---

## External Resources

| Resource | Description |
|----------|-------------|
| **[CMAQ GitHub Repository](https://github.com/USEPA/CMAQ)** | Official source code repository |
| **[CMAQ Documentation Portal](https://www.epa.gov/cmaq)** | Official EPA CMAQ website |
| **[CMAS Center](https://www.cmascenter.org/)** | Community Modeling and Analysis System — training, data, support |
| **[CMAQ Users' Guide (PDF)](https://github.com/USEPA/CMAQ/blob/main/DOCS/Users_Guide/CMAQ_UG.pdf)** | Complete user manual |
| **[CMAS Data Warehouse](https://www.cmascenter.org/cmaq/)** | Benchmark data, test cases, input datasets |
| **[CMAQ Google Group](https://groups.google.com/g/cmaq-users)** | User discussion and support forum |

---

## Acknowledgments

CMAQ is the product of nearly three decades of collaborative research involving hundreds of atmospheric scientists, software engineers, and policy analysts across the EPA, research institutions, universities, and the broader air quality modeling community.

This wiki is maintained by the CMAQ community and is published as part of the open-source CMAQ distribution.

---

> **Note:** This wiki covers **CMAQ v5.5** (the current release). Documentation for older versions may differ in structure and content.
