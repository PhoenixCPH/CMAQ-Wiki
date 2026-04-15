This guide walks you through running your first CMAQ simulation from start to finish using the official benchmark test case. The benchmark serves two critical purposes: **familiarizing new users with the CMAQ workflow** and **verifying that your installation produces results consistent with the reference build**. The benchmark is a two-day simulation (July 1–2, 2018) on a 100 × 105 × 35 grid covering the northeastern United States at 12-km resolution.

Two benchmark configurations are officially maintained: **CB6R5 with M3DRY deposition** (the traditional baseline) and **CRACMM2 with STAGE deposition** (the newer chemistry mechanism with updated deposition physics). This walkthrough uses the CB6R5 configuration as the primary example; differences for CRACMM2 are noted where they diverge.

Sources: [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L1-L5), [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L1-L5)

## Benchmark Workflow Architecture

Understanding the end-to-end benchmark pipeline helps orient each step within the larger CMAQ modeling system. The diagram below shows how data flows from the repository through compilation, execution, and verification.

```mermaid
flowchart TD
    A["Clone CMAQ Repository<br/>git clone USEPA/CMAQ"] --> B["Create Working Branch<br/>git checkout -b my_branch"]
    B --> C["Configure Build Environment<br/>source config_cmaq.csh gcc"]
    C --> D["Download Benchmark Data<br/>~10 GB input + ref_output"]
    D --> E["Configure Build Script<br/>bldit_cctm.csh"]
    E --> F["Compile CCTM Executable<br/>./bldit_cctm.csh gcc"]
    F --> G["Configure Run Script<br/>run_cctm_Bench_CB6R5.csh"]
    G --> H["Execute Simulation<br/>mpirun -np 32 CCTM_v55.exe"]
    H --> I["Verify Results<br/>Compare with ref_output"]
    
    C -.->|sets| C1["Compiler Flags"]
    C -.->|sets| C2["Library Paths<br/>netCDF, I/O API, MPI"]
    
    F -.->|produces| F1["BLD_CCTM_v55_gcc_<br/>cb6r5_ae7_aq_m3dry/"]
    
    H -.->|writes| H1["CCTM_ACONC_*.nc"]
    H -.->|writes| H2["CCTM_WETDEP1_*.nc"]
    H -.->|writes| H3["CTM_LOG_*.log"]
    
    I -->|"✅ Match"| J["Installation Verified"]
    I -->|"⚠️ Differences"| K["Check compiler, domain decomposition"]
    
    style A fill:#e1f5fe
    style J fill:#c8e6c9
    style K fill:#fff9c4
```

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L250), [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L1-L120), [run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L1-L90)

## Step-by-Step Execution Guide

### Phase 1: Repository Setup and Branch Management

Begin by cloning the CMAQ repository and creating a dedicated working branch. Leaving the `main` branch unperturbed ensures you can pull upstream updates cleanly in the future.

```bash
# Clone the repository
git clone -b main https://github.com/USEPA/CMAQ.git CMAQ_REPO
cd CMAQ_REPO

# Create a working branch
git checkout -b my_branch
```

For users who prefer to keep build artifacts outside the repository, the `bldit_project.csh` script replicates the CMAQ folder structure into a separate install directory defined by `$CMAQ_HOME`. Set this variable in the script before execution.

Sources: [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L18-L36), [config_cmaq.csh](config_cmaq.csh#L20-L28)

### Phase 2: Configure the Build Environment

The `config_cmaq.csh` script is the central configuration hub. It establishes compiler identity, optimization flags, and symbolic links to required libraries. Source the script with your target compiler:

```bash
source config_cmaq.csh gcc          # or: intel, pgi
source config_cmaq.csh gcc 9.5      # optionally specify version
```

The script sets the following critical environment variables:

| Variable | Purpose | Example Value |
|---|---|---|
| `CMAQ_HOME` | Root install directory | `$cwd` |
| `CMAQ_REPO` | Repository location | `$CMAQ_HOME` or separate path |
| `CMAQ_DATA` | Input data directory | `$CMAQ_HOME/data` |
| `CMAQ_LIB` | Library symlink target | `$CMAQ_HOME/lib/{arch}/{compiler}` |
| `myFC` | Fortran compiler wrapper | `mpifort` (gcc), `mpiifort` (intel) |
| `myFSTD` | Optimization flags | `-O3 -funroll-loops ...` |
| `myDBG` | Debug flags | `-Wall -O0 -g -fcheck=all ...` |

The script then creates symbolic links under `$CMAQ_LIB` to your pre-installed **netCDF C**, **netCDF Fortran**, **I/O API**, and **MPI** libraries. Before sourcing `config_cmaq.csh`, ensure the four `*_LIB_DIR` and `*_INCL_DIR` variables point to your actual library installations.

The script validates that `libnetcdf.a`, `libnetcdff.a`, `libioapi.a`, and `m3utilio.mod` exist in the linked directories, exiting with an error if any are missing.

Sources: [config_cmaq.csh](config_cmaq.csh#L200-L250), [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L52-L78)

### Phase 3: Download Benchmark Input and Reference Output

Download the two-day benchmark dataset from the CMAS Center AWS S3 bucket. The dataset includes meteorological inputs, emissions, initial conditions, boundary conditions, and the reference output for comparison.

```bash
cd $CMAQ_DATA

# Download and extract input data
wget https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/CMAQv5.4_2018_12NE3_Benchmark_2Day_Input.tar.gz
tar -xzvf CMAQv5.4_2018_12NE3_Benchmark_2Day_Input.tar.gz

# Download and extract reference output
mkdir ref_output && cd ref_output
wget https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/output_CCTM_v55_gcc_Bench_2018_12NE3_cb6r5_ae7_aq_m3dry.tar.gz
tar -xzvf output_CCTM_v55_gcc_Bench_2018_12NE3_cb6r5_ae7_aq_m3dry.tar.gz
```

For the **CRACMM2/STAGE** benchmark, substitute the corresponding filenames: `CMAQv5.5_2018_12NE3_Benchmark_cracmm2_stage_2Day_Input.tar.gz` and `output_CCTM_v55_gcc_Bench_2018_12NE3_cracmm2_stage.tar.gz`.

Sources: [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L84-L98), [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L84-L98)

### Phase 4: Compile the CCTM Executable

Copy the template build script and customize it for your benchmark configuration. The key science module settings for the CB6R5 benchmark are:

| Module | Setting | Source Path |
|---|---|---|
| `ParOpt` | **Enabled** (MPI) | Build control |
| `ModGrid` | `grid/cartesian` | Grid configuration |
| `DepMod` | `m3dry` | Dry deposition ([M3DRY](CCTM/src/depv/m3dry)) |
| `ModAdv` | `wrf_cons` | 3D advection |
| `ModHdiff` | `hdiff/multiscale` | Horizontal diffusion |
| `ModVdiff` | `vdiff/acm2_m3dry` | Vertical diffusion |
| `ModAero` | `aero/aero7` | Aerosol module |
| `ModCloud` | `cloud/acm_ae7` | Cloud chemistry |
| `Mechanism` | `cb6r5_ae7_aq` | Chemical mechanism |
| `ChemSolver` | `ebi` | Gas-phase solver |
| `ModBiog` | `biog/beis4` | Inline biogenic emissions |
| `ModPlmrs` | `plrise/smoke` | Inline plume rise |

```bash
cd $CMAQ_HOME/CCTM/scripts
cp bldit_cctm.csh bldit_cctm_cb6r5_ae7_aq_m3dry.csh
# Edit: ensure set ParOpt is uncommented (MPI), set DepMod = m3dry
./bldit_cctm_cb6r5_ae7_aq_m3dry.csh gcc |& tee bldit_cctm_cb6r5_ae7_aq_m3dry.log
```

After compilation, verify that the build directory contains the control namelist:

```bash
cd BLD_CCTM_v55_gcc_cb6r5_ae7_aq_m3dry
ls CMAQ_Control_DESID_cb6r5_ae7_aq.nml
```

**Note:** Building ICON and BCON executables is **optional** for the benchmark, since initial and boundary condition files are included in the benchmark input dataset.

Sources: [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L95-L165), [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L104-L163)

### Phase 5: Configure and Execute the Run Script

The run script `run_cctm_Bench_2018_12NE3_CB6R5.csh` orchestrates the simulation. Configure these parameters before execution:

```csh
setenv compiler gcc
setenv compilerVrsn 9.5
setenv INPDIR  ${CMAQ_DATA}/2018_12NE3

# MPI processor grid (must satisfy NPCOL × NPROW = total processors)
@ NPCOL  =  8 ; @ NPROW =  4
@ NPROCS = $NPCOL * $NPROW    # = 32
setenv NPCOL_NPROW "$NPCOL $NPROW"
```

The run script then sets a series of `CTM_*` environment variables that control CCTM science options at runtime. The following are enabled (`Y`) for the benchmark:

| Runtime Flag | Description |
|---|---|
| `CTM_OCEAN_CHEM` | Ocean halogen chemistry and sea spray aerosol emissions |
| `KZMIN` | Minimum eddy diffusivity from land use fraction |
| `PX_VERSION` | WRF PX land surface model |
| `CTM_ABFLUX` | Bidirectional ammonia flux |
| `CTM_BIDI_FERT_NH3` | Fertilizer NH₃ subtraction for BiDi calculation |
| `CTM_SFC_HONO` | Surface HONO interaction |
| `CTM_GRAV_SETL` | Aerosol gravitational sedimentation in vdiff |
| `CTM_BIOGEMIS_BE` | Inline BEIS biogenic emissions |

Execute the simulation:

```bash
./run_cctm_Bench_2018_12NE3_CB6R5.csh |& tee cctm.log
```

Under the hood, the script invokes `mpirun -np $NPROCS $BLD/CCTM_v55.exe` for each simulation day, loops over the date range (`2018-07-01` to `2018-07-02`), and produces a timing report at completion.

Sources: [run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L87-L175), [run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L280-L310)

### Phase 6: Verify Simulation Completion and Results

A successful run writes the following sentinel to every processor log file:

```
>>---->  Program completed successfully  <----<<
```

Log files are moved from `$CMAQ_HOME/CCTM/scripts` to the output directory:

```
$CMAQ_DATA/output_CCTM_v55_gcc_Bench_2018_12NE3_cb6r5_ae7_aq_m3dry/LOGS/
```

The output directory contains up to 23 netCDF files including:

| File Prefix | Content |
|---|---|
| `CCTM_ACONC_*.nc` | Hourly average species concentrations (226 variables) |
| `CCTM_CONC_*.nc` | Instantaneous species concentrations |
| `CCTM_CGRID_*.nc` | Full 3D concentration grid (used for restart) |
| `CCTM_WETDEP1_*.nc` | Cumulative hourly wet deposition fluxes (136 variables) |
| `CCTM_DRYDEP_*.nc` | Dry deposition fluxes |
| `CCTM_BUDGET_*.nc` | Mass budget diagnostics |
| `CCTM_DEPV_*.nc` | Deposition velocities (if enabled) |

Compare your `CCTM_ACONC_*.nc` and `CCTM_WETDEP1_*.nc` files against the reference output in `$CMAQ_DATA/ref_output/`. Use [VERDI](https://www.verdi-tool.org/) for visual tile plots, or I/O API Tools / R for statistical comparison.

Sources: [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L200-L273), [run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L360-L420)

## Troubleshooting Common Issues

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `ERROR: libnetcdf.a does not exist` | Library paths not set in `config_cmaq.csh` | Verify `NETCDF_LIB_DIR` points to actual library directory |
| `ERROR: libioapi.a does not exist` | I/O API not compiled or path incorrect | Set `IOAPI_LIB_DIR` to the I/O API build output |
| CCTM exits without `Program completed successfully` | Input file path error | Check log for "Error: file not found" messages; verify `$INPDIR` |
| MPI errors at end of log | Incorrect `mpirun` invocation | Consult system admin for correct MPI launcher (`srun`, `mpirun`, `mpiexec`) |
| Missing `CCTM_CGRID_*.nc` in output | Simulation aborted mid-day | Check `CTM_LOG_000.*.log` for the last error message |
| Small numerical differences vs reference | Domain decomposition or compiler variance | Expected behavior; differences manifest in AH2O, AH3OP upper layers |

**Expected numerical variance:** Even with a correct installation, minor differences from the reference output are normal due to different domain decompositions (`NPCOL × NPROW` settings) and compiler versions. Differences concentrate in species with short atmospheric lifetimes and large spatiotemporal derivatives—primarily aerosol water (AH2O) and aerosol acidity (AH3OP). Key species like ASO₄, ANO₃, ACL, and ALOO₁ should match closely.

Sources: [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L240-L273), [config_cmaq.csh](config_cmaq.csh#L218-L240)

## Benchmark Configuration Quick Reference

| Parameter | CB6R5/M3DRY | CRACMM2/STAGE |
|---|---|---|
| **Mechanism** | `cb6r5_ae7_aq` | `cracmm2` |
| **Deposition** | `m3dry` | `stage` |
| **Aerosol** | `aero7` | `cracmm` |
| **Cloud** | `acm_ae7` | `acm_cracmm` |
| **Gas solver** | `ebi` | `ebi` |
| **Vertical diffusion** | `acm2_m3dry` | `acm2_stage` |
| **Run script** | `run_cctm_Bench_2018_12NE3_CB6R5.csh` | `run_cctm_Bench_2018_12NE3_CRACMM2.csh` |
| **Reference output** | `output_CCTM_v55_gcc_Bench_2018_12NE3_cb6r5_ae7_aq_m3dry` | `output_CCTM_v55_gcc_Bench_2018_12NE3_cracmm2_stage` |
| **Domain** | 100 × 105 × 35, 12-km NE US | Same |
| **Simulation dates** | 2018-07-01 to 2018-07-02 | Same |

Sources: [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L110-L165), [CMAQ_UG_tutorial_benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark.md#L120-L163), [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L120-L163)

## Recommended Reading Progression

After completing the benchmark walkthrough, proceed through the following pages to deepen your understanding:

1. **[Model Input Data and Test Cases](7-model-input-data-and-test-cases)** — Understand the full set of input files required by CCTM and where to obtain them for your own simulations
2. **[Execution Scripts and Runtime Parameters](8-execution-scripts-and-runtime-parameters)** — Learn to customize run scripts for different domains, date ranges, and science options
3. **[CMAQ Modeling System Overview](9-cmaq-modeling-system-overview)** — Explore the broader architecture including MCIP, ICON, BCON, and postprocessing tools
4. **[Preprocessor Pipeline (MCIP, ICON, BCON)](10-preprocessor-pipeline-mcip-icon-bcon)** — Learn to generate your own initial and boundary conditions for custom domains