The Community Multiscale Air Quality (CMAQ) modeling system is a comprehensive suite of Fortran-based programs for simulating atmospheric pollutant concentrations. This guide provides a condensed, end-to-end workflow for beginners to obtain, configure, build, and run their first CMAQ simulation — from an empty directory to verified output.

## The CMAQ Workflow at a Glance

Running a complete CMAQ simulation involves a chain of interdependent programs. The diagram below illustrates the data flow from raw meteorological inputs through pre-processing, core modeling, and post-processing:

```mermaid
flowchart TD
    WRF["WRF Meteorology Model"] --> MCIP
    EMISS["Emissions (SMOKE / Inline)"] --> ICON
    EMISS --> BCON
    EMISS --> CCTM

    MCIP["MCIP\nMeteorology-Chemistry\nInterface Processor"] --> ICON
    MCIP["MCIP"] --> BCON
    MCIP --> CCTM

    ICON["ICON\nInitial Conditions\nPreprocessor"] --> CCTM
    BCON["BCON\nBoundary Conditions\nPreprocessor"] --> CCTM

    CCTM["CCTM\nChemistry Transport Model"] --> COMBINE
    CCTM --> HR2DAY

    COMBINE["combine\nOutput Aggregator"] --> EVAL
    HR2DAY["hr2day\nDaily Metrics"] --> EVAL

    EVAL["Model Evaluation\n(sitecmp, VERDI, etc.)"]

    classDef prep fill:#e1f5fe,stroke:#01579b
    classDef core fill:#fff3e0,stroke:#e65100
    classDef post fill:#e8f5e9,stroke:#1b5e20
    classDef ext fill:#f3e5f5,stroke:#4a148c

    class WRF,EMISS ext
    class MCIP,ICON,BCON prep
    class CCTM core
    class COMBINE,HR2DAY,EVAL post
```

The five-stage pipeline consists of:

| Stage | Component | Purpose | Source Directory |
|:---|:---|:---|:---|
| 1. Meteorology | MCIP | Converts WRF output to CMAQ-compatible I/O API format | [`PREP/mcip`](PREP/mcip/README.md) |
| 2. Initial Conditions | ICON | Generates starting concentration fields for the model domain | [`PREP/icon`](PREP/icon/README.md) |
| 3. Boundary Conditions | BCON | Creates lateral boundary concentration profiles | [`PREP/bcon`](PREP/bcon/README.md) |
| 4. Core Transport & Chemistry | CCTM | Solves advection, diffusion, emissions, chemistry, and deposition | [`CCTM`](CCTM/README.md) |
| 5. Post-Processing | combine, hr2day, sitecmp | Aggregates, transforms, and evaluates model output | [`POST`](POST/README.md) |

Sources: [README.md](README.md#L1-L104), [CMAQ_UG_ch02_program_structure.md](DOCS/Users_Guide/CMAQ_UG_ch02_program_structure.md#L1-L51), [PREP/README.md](PREP/README.md#L1-L15), [POST/README.md](POST/README.md#L1-L24)

## Step 1 — Obtain the Source Code

Clone the official CMAQ repository from GitHub. The `main` branch always contains the latest released version (currently CMAQv5.5):

```bash
git clone -b main https://github.com/USEPA/CMAQ.git CMAQ_REPO
cd CMAQ_REPO
```

This produces six top-level directories: `CCTM` (core model), `PREP` (preprocessors), `POST` (postprocessors), `PYTOOLS` (Python utilities), `UTIL` (developer tools), and `DOCS` (documentation). A recommended practice is to create a separate working branch to keep `main` clean for future updates:

```bash
git checkout -b my_simulation
```

Sources: [README.md](README.md#L35-L48), [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L1-L80), [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L1-L50)

## Step 2 — Set Up the Build Environment

CMAQ requires three external libraries compiled with the same Fortran compiler: **MPI**, **netCDF** (C + Fortran), and **I/O API** (version 3.2, tagged 20200828). Once these libraries are installed on your system, configure CMAQ by editing [`config_cmaq.csh`](config_cmaq.csh#L1-L250) — the central environment script that maps your system library paths into the CMAQ build tree.

The script supports three compiler families, each requiring distinct path settings:

| Compiler | Fortran Compiler (`myFC`) | Optimized Flags (`myFSTD`) | Config Block |
|:---|:---|:---|:---|
| Intel | `mpiifort` | `-O3 -fno-alias -mp1 -fp-model source ...` | [`config_cmaq.csh`](config_cmaq.csh#L62-L90) |
| PGI | `mpifort` | `-O3` | [`config_cmaq.csh`](config_cmaq.csh#L92-L118) |
| GCC (gfortran) | `mpifort` | `-O3 -funroll-loops -finit-character=32 ...` | [`config_cmaq.csh`](config_cmaq.csh#L120-L148) |

Initialize the environment by sourcing the configuration script with your compiler name:

```bash
source config_cmaq.csh intel    # or: gcc, pgi
```

This command creates two key directories under your project root: `data/` (for input/output files) and `lib/` (symbolic links to your system libraries). The script validates that `libnetcdf.a`, `libnetcdff.a`, `libioapi.a`, and `m3utilio.mod` exist at their expected locations before proceeding.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L250), [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L100-L140), [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L60-L165)

## Step 3 — (Optional) Work Outside the Repository

For production work, it is recommended to separate build scripts from version-controlled source code. The `bldit_project.csh` script replicates the CMAQ directory structure into a user-defined project directory:

```bash
# Edit bldit_project.csh to set your CMAQ_HOME path
vi bldit_project.csh
./bldit_project.csh
```

After this step, `CMAQ_HOME` becomes the working root for all build and run operations, while `CMAQ_REPO` continues to track the upstream git repository.

Sources: [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L82-L99), [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L35-L50)

## Step 4 — Download Benchmark Data

The fastest way to validate your installation is to run the provided benchmark test case. The benchmark uses a 12-km resolution domain over the northeastern United States (100×105 grid cells, 35 vertical layers) spanning two simulation days. Download the input data and reference output from the CMAS Data Warehouse:

```bash
cd $CMAQ_DATA
wget https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/CMAQv5.5_2018_12NE3_Benchmark_cracmm2_stage_2Day_Input.tar.gz
tar xvzf CMAQv5.5_2018_12NE3_Benchmark_cracmm2_stage_2Day_Input.tar.gz

mkdir ref_output && cd ref_output
wget https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/output_CCTM_v55_gcc_Bench_2018_12NE3_cracmm2_stage.tar.gz
tar -xzvf output_CCTM_v55_gcc_Bench_2018_12NE3_cracmm2_stage.tar.gz
```

The benchmark data includes all required pre-processed inputs (meteorology, initial conditions, boundary conditions, and emissions), allowing you to skip the preprocessing pipeline for your first run.

Sources: [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L52-L80), [CMAQ_Data.md](DOCS/CMAQ_Data.md#L1)

## Step 5 — Configure and Build CCTM

Navigate to the CCTM build scripts directory and create a configuration-specific copy of the build script:

```bash
cd $CMAQ_HOME/CCTM/scripts
cp bldit_cctm.csh bldit_cctm_myrun.csh
```

Key build-time options in the script control the model's scientific configuration. The most critical settings are:

| Option | Variable | Effect | Default |
|:---|:---|:---|:---|
| Parallel execution | `set ParOpt` | Enables MPI multi-processor builds | Enabled |
| Debug mode | `set Debug_CCTM` | Compiles with `-O0 -g` and runtime checks | Disabled |
| Source mechanism | `Mechnism` line | Selects chemical mechanism (e.g., `cb6r5`, `cracmm2`) | Mechanism-specific |
| ISAM source apportionment | `set ISAM_CCTM` | Activates source tracking module | Disabled |
| DDM-3D sensitivity | `set DDM3D_CCTM` | Activates decoupled direct method | Disabled |

The chemical mechanism selection determines which gas-phase reactions, aerosol modules, and species list are compiled into the executable. Available mechanisms are located in [`CCTM/src/MECHS/`](CCTM/src/MECHS/).

After editing your build script, compile the CCTM executable:

```bash
source bldit_cctm_myrun.csh intel |& tee build_cctm.log
```

A successful build produces an executable named `CCTM_v55.exe` (or `CCTM_v55_ISAM.exe`, etc.) inside a build directory such as `BLD_CCTM_v55_intel/`. The `bldmake` utility orchestrates the compilation by extracting source from the repository, generating a dependency-aware Makefile, and invoking `make`.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L1-L100), [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L142-L200), [CCTM/README.md](CCTM/README.md#L1-L22)

## Step 6 — Run the Simulation

With the executable built and benchmark data in place, configure the run script and execute:

```bash
cd $CMAQ_HOME/CCTM/scripts
cp run_cctm_Bench_2018_12NE3_CRACMM2.csh run_cctm_myrun.csh
# Edit run_cctm_myrun.csh to verify paths and settings
source run_cctm_myrun.csh |& tee run_cctm.log
```

The run script sets all required environment variables (domain geometry, file paths, simulation dates, and science options) before invoking the CCTM executable via `mpirun`. During execution, CCTM writes:

- **Main log file** (`run_cctm.log`) — simulation metadata, timing, and configuration summary
- **Processor-specific logs** (`CTM_LOG_000.v55_...log`) — per-MPI-rank diagnostics
- **Output files** — concentration fields (CONC), averaged concentrations (ACONC), deposition fluxes (DRYDEP, WETDEP), and others depending on the build configuration

Sources: [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L202-L260), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L1-L832)

## Step 7 — Verify Results Against Reference Output

After the simulation completes, compare your output against the reference data to confirm numerical correctness. Key verification checks include:

| Check | Method | Expected Result |
|:---|:---|:---|
| Log file completion | Scan `run_cctm.log` for "Program completed" | Clean exit with no errors |
| Output file presence | `ls $CMAQ_DATA/.../CCTM_*` | CONC, ACONC, and other expected files exist |
| Numerical agreement | `diff` or `ncmp` against `ref_output/` files | Differences within floating-point tolerance |

If your output matches the reference data within machine precision, the CMAQ installation is verified and ready for production simulations.

Sources: [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L200-L268), [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L260-L300)

## Repository Structure Quick Reference

Understanding where key files live in the repository accelerates both setup and development:

```
CMAQ_REPO/
├── config_cmaq.csh          ← Central compiler & library configuration
├── CCTM/
│   ├── scripts/
│   │   ├── bldit_cctm.csh   ← CCTM build script (edit science options here)
│   │   └── run_cctm_*.csh   ← CCTM run scripts (edit runtime options here)
│   └── src/                 ← All Fortran/C source code
│       ├── driver/          ← Main model loop (cmaq_main.F, driver.F)
│       ├── MECHS/           ← Chemical mechanism definitions
│       ├── gas/             ← Gas-phase chemistry solvers
│       ├── aero/            ← Aerosol dynamics modules
│       ├── cloud/           ← Cloud and aqueous chemistry
│       ├── depv/            ← Dry deposition schemes (M3DRY, STAGE)
│       └── ...              ← Transport, emissions, diagnostics
├── PREP/                    ← Preprocessors (MCIP, ICON, BCON)
├── POST/                    ← Postprocessors (combine, hr2day, sitecmp)
├── UTIL/                    ← Developer tools (bldmake, chemmech, jproc)
├── PYTOOLS/                 ← Python utilities (shp2cmaq, dmschlo)
└── DOCS/                    ← User's Guide, Developer's Guide, Tutorials
```

Sources: [README.md](README.md#L50-L64), [CMAQ_UG_ch05_running_a_simulation.md](DOCS/Users_Guide/CMAQ_UG_ch05_running_a_simulation.md#L82-L140)

## Recommended Reading Path

After completing this Quick Start, follow the catalog progression below to deepen your understanding:

| Your Goal | Next Page |
|:---|:---|
| Understand hardware and software prerequisites | [Hardware and Software Prerequisites](3-hardware-and-software-prerequisites) |
| Learn how the build system and Makefiles work | [Compiler Configuration and Build System](4-compiler-configuration-and-build-system) |
| Set up I/O API, netCDF, and MPI from source | [Library Dependencies (I/O API, netCDF, MPI)](5-library-dependencies-i-o-api-netcdf-mpi) |
| Follow a complete benchmark tutorial step-by-step | [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough) |
| Understand the full CMAQ modeling system architecture | [CMAQ Modeling System Overview](9-cmaq-modeling-system-overview) |