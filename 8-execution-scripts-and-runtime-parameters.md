This document explains how CMAQ simulations are configured, built, and executed through its shell script infrastructure. Understanding this layer is essential for running simulations, customizing model behavior, and troubleshooting execution issues. The script architecture forms a three-tier configuration hierarchy that separates environment setup, compile-time decisions, and runtime parameters into distinct but interconnected layers.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L50), [CCTM/README.md](CCTM/README.md#L1-L22)

## Script Architecture Overview

CMAQ uses a cascading script architecture where each layer inherits and extends configuration from the previous one. The execution flow progresses from environment initialization through compilation to model execution, with each script responsible for a specific phase of the modeling workflow.

```mermaid
flowchart TD
    A[config_cmaq.csh] -->|sets compiler, library paths| B[bldit_cctm.csh]
    A -->|same environment| C[run_cctm.csh]
    B -->|selects science modules| D[Compile-time Configuration]
    D -->|produces| E[CCTM_v55.exe]
    C -->|sets env variables| F[Runtime Configuration]
    F -->|launches via| G[mpirun -np NPROCS]
    G --> E
    E --> H[cmaq_main.F]
    H --> I[CMAQ_DRIVER loop]
    
    style A fill:#2d5f8a,color:#fff
    style B fill:#4a90c4,color:#fff
    style C fill:#4a90c4,color:#fff
    style E fill:#8a2d5f,color:#fff
    style G fill:#5f8a2d,color:#fff
```

The architecture follows a clear separation of concerns: `config_cmaq.csh` establishes the computational environment, `bldit_cctm.csh` determines which science modules are compiled into the executable, and `run_cctm.csh` controls simulation behavior through environment variables passed to the Fortran program at launch. This design enables a single executable to support multiple simulation configurations by varying only the runtime environment.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L60), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L1-L60), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L1-L60), [CCTM/src/driver/cmaq_main.F](CCTM/src/driver/cmaq_main.F#L35-L55)

## Environment Configuration Layer

The `config_cmaq.csh` script serves as the foundation for all CMAQ operations. It establishes compiler settings, library paths, and directory structure conventions that downstream scripts depend upon. The script accepts a compiler identifier as its primary argument and configures the environment accordingly.

| Variable | Purpose | Intel Default | GCC Default |
|----------|---------|---------------|-------------|
| `myFC` | Fortran compiler | `mpiifort` | `mpifort` |
| `myCC` | C compiler | `icc` | `gcc` |
| `myFSTD` | Optimization flags | `-O3 -fno-alias -mp1 -fp-model source` | `-O3 -funroll-loops -finit-character=32` |
| `myDBG` | Debug flags | `-O0 -g -check bounds -check uninit` | `-Wall -O0 -g -fcheck=all` |
| `IOAPI_DIR` | I/O API library path | `$CMAQ_LIB/ioapi` | `$CMAQ_LIB/ioapi` |
| `NETCDF_DIR` | netCDF C library path | `$CMAQ_LIB/netcdf` | `$CMAQ_LIB/netcdf` |
| `NETCDFF_DIR` | netCDF Fortran library path | `$CMAQ_LIB/netcdff` | `$CMAQ_LIB/netcdff` |
| `MPI_DIR` | MPI library path | `$CMAQ_LIB/mpi` | `$CMAQ_LIB/mpi` |

The script creates a standardized library directory structure under `$CMAQ_HOME/lib/<architecture>/<compiler>/` and establishes symbolic links to the actual library installations. It validates the presence of critical libraries (`libnetcdf.a`, `libnetcdff.a`, `libioapi.a`, `m3utilio.mod`) before allowing the configuration to proceed, preventing cascading build failures from missing dependencies.

Sources: [config_cmaq.csh](config_cmaq.csh#L45-L90), [config_cmaq.csh](config_cmaq.csh#L195-L250)

## Build-Time Configuration

The `bldit_cctm.csh` script determines which science modules, chemical mechanisms, and computational features are compiled into the CCTM executable. These choices are fixed at compile time and cannot be altered during simulation execution. The script constructs a Makefile through the `bldmake` utility and compiles the resulting source tree.

### Science Module Selection

Each atmospheric process in CMAQ has interchangeable implementations. The build script selects one implementation per process category:

| Module Category | Variable | Available Options | Default |
|----------------|----------|-------------------|---------|
| Grid configuration | `ModGrid` | `grid/cartesian` | `grid/cartesian` |
| Horizontal advection | `ModAdv` | `wrf_cons`, `local_cons` | `wrf_cons` |
| Horizontal diffusion | `ModHdiff` | `hdiff/multiscale` | `hdiff/multiscale` |
| Vertical diffusion | `ModVdiff` | `vdiff/acm2_m3dry`, `vdiff/acm2_stage` | depends on `DepMod` |
| Deposition | `DepMod` | `m3dry`, `stage` | `m3dry` |
| Gas chemistry solver | `ChemSolver` | `ebi`, `ros3`, `smvgear` | `ebi` |
| Aerosol chemistry | `ModAero` | `aero/aero6`, `aero/aero7`, `aero/cracmm` | depends on mechanism |
| Cloud chemistry | `ModCloud` | `cloud/acm_ae6`, `cloud/acm_ae7`, `cloud/acm_cracmm` | depends on mechanism |
| Photolysis | `ModPhot` | `phot/inline`, `phot/table` | `phot/inline` |
| Biogenic emissions | `ModBiog` | `biog/beis4`, `biog/megan3` | `biog/beis4` |
| Plume rise | `ModPlmrs` | `plrise/smoke` | `plrise/smoke` |

### Chemical Mechanism Configuration

The mechanism selection cascades through multiple module choices. When `Mechanism` is set to `cb6r5_ae7_aq`, the script automatically selects `aero/aero7` for aerosol chemistry and `cloud/acm_ae7` for cloud chemistry. The gas-phase solver defaults to `ebi` (Explicit Quasi-Steady-State) for all mechanisms except `cb6r5m_ae7_aq`, which uses `ros3`. Mechanisms containing `ae6` trigger the aerosol6/cloud_acm_ae6 modules, while `cracmm` mechanisms select the CRACMM-specific implementations.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L70-L150), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L155-L200)

### Instrumented Model Compilation

Specialized analysis capabilities require compile-time activation through uncommenting specific directives:

| Directive | Purpose | Runtime Variable |
|-----------|---------|------------------|
| `ISAM_CCTM` | Integrated Source Apportionment Method | `CTM_ISAM` |
| `DDM3D_CCTM` | Decoupled Direct Method in 3D | `CTM_DDM3D` |
| `build_twoway` | WRF-CMAQ two-way coupling | N/A (separate executable) |
| `build_parallel_io` | Parallel I/O via pnetcdf | N/A |
| `Debug_CCTM` | Debug compilation | N/A |

When `ISAM_CCTM` is enabled, the version identifier changes to `v55_ISAM`, producing an executable named `CCTM_v55_ISAM.exe`. Similarly, `DDM3D_CCTM` produces `CCTM_v55_DDM3D.exe`. This naming convention ensures that instrumented executables remain distinct from the standard build.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L50-L70), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L160-L170)

## Runtime Configuration Layer

The run script (`run_cctm.csh`) controls simulation behavior through environment variables that the Fortran program reads at initialization. This layer provides maximum flexibility because it requires no recompilation. The available run scripts in the repository demonstrate different configuration combinations for benchmark cases.

| Script | Mechanism | Deposition | Special Features |
|--------|-----------|------------|------------------|
| `run_cctm_Bench_2018_12NE3_CB6R5.csh` | cb6r5_ae7_aq | m3dry | Standard benchmark |
| `run_cctm_Bench_2018_12NE3_CRACMM2.csh` | cracmm2 | stage | CRACMM mechanism |
| `run_cctm_Bench_2018_12NE3_cb6r5_m3dry_ddm.csh` | cb6r5_ae7_aq | m3dry | DDM-3D sensitivities |
| `run_cctm_Bench_2018_12NE3.WRFCMAQ.csh` | cb6r5_ae7_aq | N/A | WRF-CMAQ coupled |
| `run_cctm_2018_12US1_v55_Base_STAGE_EM_CRACMM.csh` | cracmm2 | stage | 12US1 domain |

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L1-L50), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh#L1-L50)

### Simulation Timing and Domain Decomposition

Temporal control parameters define the simulation window and output frequency using HHMMSS format encoding. The `NEW_START` flag determines whether the simulation initializes from ICON files or restarts from a previous CGRID output.

| Variable | Format | Example | Description |
|----------|--------|---------|-------------|
| `START_DATE` | YYYY-MM-DD | `2018-07-01` | Simulation start date |
| `END_DATE` | YYYY-MM-DD | `2018-07-02` | Simulation end date |
| `STTIME` | HHMMSS | `000000` | Start time (GMT) |
| `NSTEPS` | HHMMSS | `240000` | Run duration (24 hours) |
| `TSTEP` | HHMMSS | `010000` | Output interval (1 hour) |
| `NEW_START` | TRUE/FALSE | `TRUE` | Fresh start vs. restart |

Parallel execution uses a 2D domain decomposition controlled by `NPCOL_NPROW`. For an 8×4 decomposition on a 32-core system, `NPCOL=8` and `NPROW=4` yields `NPROCS=32` processes. The total processor count must divide evenly into the domain dimensions for optimal load balancing. Serial execution uses `"1 1"`.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L62-L90)

### Numerical Integration Parameters

Synchronization timestep controls govern the adaptive subcycling within each output timestep. The model dynamically adjusts its internal timestep based on CFL stability criteria and horizontal divergence limits.

| Variable | Default | Description |
|----------|---------|-------------|
| `CTM_MAXSYNC` | 720 | Maximum synchronization timestep (seconds) |
| `CTM_MINSYNC` | 60 | Minimum synchronization timestep (seconds) |
| `SIGMA_SYNC_TOP` | 0.7 | Sigma level above which sync step is determined |
| `CTM_ADV_CFL` | 0.75 | Maximum CFL number for advection stability |
| `ADV_HDIV_LIM` | 0.9 | Maximum horizontal divergence limit for timestep adjustment |
| `RB_ATOL` | 1.0E-07 | ROS3 solver absolute tolerance (if used) |

These parameters directly affect simulation stability and performance. A higher `CTM_ADV_CFL` allows larger timesteps but risks numerical instability, while lower values ensure stability at the cost of increased computation time.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L95-L105)

### Science Process Control Flags

Runtime toggles enable or disable specific atmospheric processes without recompilation. These flags provide a secondary control layer complementing the compile-time module selection.

| Variable | Default | Description |
|----------|---------|-------------|
| `CTM_OCEAN_CHEM` | Y | Ocean halogen chemistry and sea spray aerosol emissions |
| `CTM_WB_DUST` | N | Inline windblown dust emissions |
| `CTM_LTNG_NO` | N | Lightning NOx emissions |
| `CTM_ABFLUX` | N | Ammonia bi-directional flux |
| `CTM_HGBIDI` | N | Mercury bi-directional flux |
| `CTM_SFC_HONO` | Y | Surface HONO interaction |
| `CTM_GRAV_SETL` | Y | Aerosol gravitational sedimentation |
| `CTM_PVO3` | N | Stratospheric O3 transport via potential vorticity |
| `CTM_BIOGEMIS_BE` | N | Inline BEIS biogenic emissions |
| `CTM_BIOGEMIS_MG` | N | Inline MEGAN biogenic emissions |
| `CTM_PROCAN` | N | Inline process analysis |
| `CTM_ISAM` | N | Source apportionment analysis |
| `CTM_DDM3D` | N | Sensitivity analysis via DDM-3D |
| `STM_SO4TRACK` | N | Sulfur tracking model |

Several flags have interdependencies. For example, `CTM_BIDI_FERT_NH3` only takes effect when `CTM_ABFLUX` is enabled, and `CTM_LTNG_NO` requires the lightning parameter file and optionally NLDN strike data. The `KZMIN` flag controls whether the minimum Kz option is used in vertical diffusion initialization.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L108-L155)

### Output Configuration

Output file specification controls which species and vertical layers are written to the concentration files. By default, all species and all layers are written, which can produce very large output files for fine-resolution domains.

| Variable | Purpose | Example |
|----------|---------|---------|
| `CONC_SPCS` | Species written to CONC file | `"O3 NO NO2"` or `"ALL"` |
| `CONC_BLEV_ELEV` | Vertical layer range for CONC | `"1 1"` (surface only) |
| `AVG_CONC_SPCS` | Species written to ACONC file | `"ALL"` |
| `ACONC_BLEV_ELEV` | Vertical layer range for ACONC | `"1 1"` |
| `AVG_FILE_ENDTIME` | ACONC timestamp convention | `N` (beginning of interval) |
| `CLOBBER_DATA` | Overwrite existing outputs | `TRUE` |

Diagnostic output files are controlled by individual flags. Each diagnostic file provides process-specific information useful for model evaluation and debugging.

| Variable | Output File | Purpose |
|----------|-------------|---------|
| `CTM_CKSUM` | N/A | Checksum report in log |
| `CTM_PHOTDIAG` | PHOTDIAG1/2/3 | Photolysis rate diagnostics |
| `CTM_SSEMDIAG` | SSEMIS | Sea spray emissions |
| `CTM_DUSTEM_DIAG` | DUSTEMIS | Windblown dust emissions |
| `CTM_DEPV_FILE` | DEPV | Deposition velocities |
| `VDIFF_DIAG_FILE` | VDIFF_DIAG | Vertical dispersion |
| `LTNGDIAG` | LTNGHRLY/LTNGCOL | Lightning NOx |
| `B3GTS_DIAG` | B3GTS_S | BEIS emissions |
| `CLD_DIAG` | N/A | Cloud diagnostics |

The `NLAYS_PHOTDIAG` and `NWAVE_PHOTDIAG` variables further filter photolysis diagnostic output by vertical layer and wavelength, respectively.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L92-L95), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L158-L178)

### I/O System Controls

The I/O-API library behavior is controlled through environment variables that govern file access patterns, error handling, and large file support.

| Variable | Options | Description |
|----------|---------|-------------|
| `IOAPI_LOG_WRITE` | T/F | Excess WRITE3 logging |
| `FL_ERR_STOP` | Y/N | Stop on inconsistent input files |
| `PROMPTFLAG` | T/F | Interactive file prompting |
| `IOAPI_OFFSET_64` | YES/NO | Support large timestep records (>2GB) |
| `IOAPI_CHECK_HEADERS` | Y/N | Validate file headers |
| `CTM_EMISCHK` | Y/N | Abort on missing emission surrogates |
| `PRINT_PROC_TIME` | Y/N | Print subprocess timing to log |
| `STDOUT` | T/F | Override I/O-API dual logging |

The `IOAPI_OFFSET_64` setting is critical for simulations with many species or fine vertical resolution, as individual timestep records can exceed 2GB. Setting this to `YES` enables 64-bit file offsets.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L180-L190)

### Input File Specification

Input files are organized by category, each with a designated directory path variable. The run script constructs full file paths by combining directory variables with date-dependent filenames within a day-loop structure.

| Category | Directory Variable | Example Files |
|----------|-------------------|---------------|
| Initial conditions | `ICpath` | `CCTM_ICON_v54_cb6r5_ae7_aq_12NE3_20180701.nc` |
| Boundary conditions | `BCpath` | `CCTM_BCON_v54_cb6r5_ae7_aq_12NE3_YYYYMMDD.nc` |
| Gridded emissions | `EMISpath` | `emis_mole_all_YYYYMMDD_12NE3_nobeis_norwc_*.ncf` |
| Point sources | `IN_PTpath` | `stack_groups_*.ncf`, `inln_mole_*.ncf` |
| Meteorology | `METpath` | `METCRO2D_*, METCRO3D_*, METBDY3D_*` |
| Lightning | `IN_LTpath` | `NLDN_*.ioapi`, `LTNG_AllParms_*.nc` |
| Ozone column | `OMIpath` | `OMI_1979_to_2019.dat` |
| Surface/ocean | `SZpath` | `OCEAN_MM_*.nc` |
| EPIC (bi-directional) | `EPICpath` | `*_EPIC0509_12NE3_*.nc` |

Meteorology files from MCIP include 2D and 3D cross-reference files (`GRIDCRO2D`, `GRIDCRO3D`), 2D and 3D meteorological fields (`METCRO2D`, `METCRO3D`), boundary files (`GRIDBDY2D`, `METBDY3D`), and land use fraction files (`LUFRAC_CRO`). Most meteorology files are day-specific, while grid description files are static.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L280-L310), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L340-L380)

### Emissions Configuration

Inline emissions processing supports multiple source categories, each configured through indexed environment variables. Gridded emissions use `GR_EMIS_XXX` patterns, while point sources use `STK_GRPS_XXX` and `STK_EMIS_XXX` patterns.

```mermaid
flowchart LR
    A[Gridded Emissions] --> A1[GRIDDED_EMIS]
    A --> A2[GR_RES_FIRES]
    B[Point Sources] --> B1[PT_NONEGU]
    B --> B2[PT_EGU]
    B --> B3[PT_OTHER]
    B --> B4[PT_AGFIRES]
    B --> B5[PT_WILDFIRES]
    C[Inline Processes] --> C1[BEIS Biogenic]
    C --> C2[MEGAN Biogenic]
    C --> C3[Sea Spray]
    C --> C4[Windblown Dust]
    C --> C5[Lightning NOx]
    
    style A fill:#4a90c4,color:#fff
    style B fill:#8a5f2d,color:#fff
    style C fill:#5f8a2d,color:#fff
```

The `N_EMIS_GR` variable specifies the number of gridded emission streams, while `N_EMIS_PT` specifies point source groups. Each stream requires a file path (`GR_EMIS_001`), a label (`GR_EMIS_LAB_001`), and a symbolic date flag (`GR_EM_SYM_DATE_001`). Point sources additionally require stack group parameter files defining stack heights, diameters, and exit velocities.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L390-L430)

## Execution Flow

The run script implements a day-loop that processes each simulation day sequentially. Within each iteration, the script constructs date-dependent file paths, verifies input availability, and launches the executable via MPI.

```mermaid
flowchart TD
    A[Start Run Script] --> B[Source config_cmaq.csh]
    B --> C[Set simulation parameters]
    C --> D{NEW_START?}
    D -->|TRUE| E[Use ICON file]
    D -->|FALSE| F[Use previous CGRID]
    E --> G[Day Loop: TODAYG to STOP_DAY]
    F --> G
    G --> H[Construct date-dependent paths]
    H --> I[Check clobber existing files]
    I --> J[Launch mpirun -np NPROCS]
    J --> K{CGRID written?}
    K -->|No| L[Abort: execution failed]
    K -->|Yes| M[Move log files to LOGDIR]
    M --> N[Set NEW_START = false]
    N --> O{More days?}
    O -->|Yes| G
    O -->|No| P[Generate timing report]
    P --> Q[Exit]
    
    style A fill:#2d5f8a,color:#fff
    style J fill:#5f8a2d,color:#fff
    style L fill:#8a2d2d,color:#fff
    style Q fill:#2d5f8a,color:#fff
```

The execution launches through `mpirun -np $NPROCS $BLD/$EXEC`, which starts the `cmaq_main.F` program across all allocated processors. The Fortran main program initializes MPI communication, reads all environment variables through `INIT_ENV_VARS`, calculates the total number of timesteps, and enters the driver loop where each timestep invokes the `CMAQ_DRIVER` subroutine to execute the full science process sequence.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L290-L310), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L700-L720), [CCTM/src/driver/cmaq_main.F](CCTM/src/driver/cmaq_main.F#L50-L90)

## Logging and Diagnostics

CMAQ produces two categories of log files during execution. The master log captures the shell script output including timing reports, while processor-specific logs contain detailed model execution information.

| Log Type | Naming Convention | Content |
|----------|-------------------|---------|
| Master log | `run_cctm.log` (user-defined) | Script output, timing summary |
| Processor logs | `CTM_LOG_XXX.${RUNID}_${YYYYMMDD}.log` | Per-process model diagnostics |
| Debug logs | `CTM_DIAG_XXX.${RUNID}_${YYYYMMDD}.log` | Debug-mode output (if enabled) |

The processor log files contain execution metadata including compiler information, working directory paths, the execution ID (containing git SHA, user ID, and timestamp), and detailed timing for each science subprocess when `PRINT_PROC_TIME` is enabled. The timing report generated at script completion provides per-day wall-clock times and average performance metrics.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L80-L85), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L780-L821)

## Common Execution Patterns

Different research objectives require different script configurations. Understanding these patterns helps in selecting the appropriate starting point for custom simulations.

| Use Case | Key Settings | Notes |
|----------|-------------|-------|
| Standard air quality simulation | `CTM_ISAM=N`, `CTM_DDM3D=N`, `CTM_PROCAN=N` | Baseline configuration |
| Source apportionment | `ISAM_CCTM` compiled, `CTM_ISAM=Y` | Requires ISAM control file |
| Sensitivity analysis | `DDM3D_CCTM` compiled, `CTM_DDM3D=Y` | Requires SEN_INPUT file |
| Process analysis | `CTM_PROCAN=Y` | Generates IPR/IRR files |
| Ocean chemistry | `CTM_OCEAN_CHEM=Y` | Requires ocean chlorophyll file |
| Biogenic emissions | `CTM_BIOGEMIS_BE=Y` or `CTM_BIOGEMIS_MG=Y` | Requires surface input files |
| Bi-directional NH3 | `CTM_ABFLUX=Y` | Requires EPIC soil/chemistry files |
| WRF-CMAQ coupled | Separate `wrf.exe` executable | Requires WRF-CMAQ build |

For instrumented models (ISAM, DDM-3D), the build script must be modified before compilation, and a correspondingly named run script variant must be used. The DDM-3D run script sets `VRSN=v55_DDM3D` to match the instrumented executable name and configures sensitivity parameter inputs through `SEN_INPUT`.

Sources: [CCTM/scripts/run_cctm_Bench_2018_12NE3_cb6r5_m3dry_ddm.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_cb6r5_m3dry_ddm.csh#L30-L50), [CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CB6R5.csh#L450-L530)

## Next Steps

To deepen your understanding of CMAQ execution, proceed to:

- **[Model Configuration Options](6-model-configuration-options)** for detailed explanation of science module settings and their physical implications
- **[CMAQ Modeling System Overview](9-cmaq-modeling-system-overview)** for architectural context of how CCTM fits within the broader modeling system
- **[Preprocessor Pipeline (MCIP, ICON, BCON)](10-preprocessor-pipeline-mcip-icon-bcon)** for understanding how input files are generated
- **[Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough)** for a hands-on execution example