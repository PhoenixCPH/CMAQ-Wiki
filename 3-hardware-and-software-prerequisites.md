Before installing or running the Community Multiscale Air Quality (CMAQ) modeling system, your compute environment must meet specific hardware and software requirements. This page documents the minimum and recommended specifications for running CMAQ simulations, from benchmark test cases to production-scale deployments.

CMAQ is a computationally intensive, MPI-parallelized atmospheric chemistry transport model. The system combines Fortran and C source code with specialized I/O libraries and optional Python postprocessing tools. Understanding these prerequisites ensures a smooth installation and prevents common build failures.

## Hardware Requirements

CMAQ hardware requirements scale directly with the spatial domain size, number of vertical layers, chemical mechanism complexity, and simulation duration. The following table summarizes requirements across different use cases.

| **Scenario** | **Processors** | **RAM** | **Storage** | **Network** |
|:---|:---:|:---:|:---:|:---|
| Benchmark tutorial (12NE3, 2-day) | 8 cores | 16 GB | 200 GB | Not required |
| Production: Southeast US (100×80×35) | 32–128 cores | 64–256 GB | 500 GB+ | InfiniBand recommended |
| Production: CONUS (459×299×35) | 128+ cores | 256 GB+ | 1 TB+ | High-speed interconnect |
| Production: Global (MPAS-CMAQ) | 128+ cores | 256 GB+ | 1 TB+ | High-speed interconnect |

**Minimum workstation configuration:** 8 processors, 16 GB RAM, and 200 GB of disk storage are sufficient for running the included benchmark test cases. The benchmark simulation uses a 100×105 grid with 35 vertical layers over the Northeast US for a 2-day period.

**Production environment recommendation:** For iterative modeling workflows involving multiple emissions scenarios, sensitivity analyses, or full-year simulations, EPA operates a Dell cluster with 128 nodes, each containing dual Intel Xeon E5-2697A v4 16-core processors (4096 total cores), 256 GB memory per node (8 GB/core), and EDR InfiniBand interconnect running Red Hat Enterprise Linux 8.

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L15-L30), [CMAQ_UG_tutorial_configure_linux_environment.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_configure_linux_environment.md#L12-L18)

### Performance Benchmarks at EPA

The following table illustrates typical run times for single-day simulations across different domain configurations at EPA:

| **Domain** | **Grid Size** | **Species** | **Input Size** | **Output Size** | **Run Time** |
|:---|:---:|:---:|:---:|:---:|:---|
| 2016 Southeast US | 100 × 80 × 35 | 218 | 6.7 GB | 6.3 GB | 8 min/day (32 cores); 47 min/day (4 cores) |
| 2016 CONUS | 459 × 299 × 35 | 219 | 18 GB | 107 GB | 50 min/day (128 cores); 90 min/day (32 cores) |
| 2016 N. Hemisphere | 187 × 187 × 44 | 255 | 15 GB | 40 GB | 25 min/day (128 cores) |
| 2018 Northeast US | 100 × 105 × 35 | 225 | 26 GB | 2 GB | 15 min/day (32 cores) |

Storage requirements include space for input meteorology files, emissions data, initial/boundary conditions, and output concentration files. Output typically includes concentration (CONC), average concentration (ACONC), 3-D concentration (CGRID), dry deposition (DRYDEP), and wet deposition (WETDEP) files.

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L32-L40)

## Operating System Requirements

CMAQ requires a **Unix-based or Unix-like operating system**. The model has been developed, tested, and validated primarily on Linux distributions.

| **OS Family** | **Supported Distributions** | **Status** |
|:---|:---|:---|
| Linux | Red Hat Enterprise Linux 8, CentOS, Ubuntu, Debian, Fedora | Primary support |
| BSD | macOS, FreeBSD, OpenBSD | Community support |
| Windows | WSL2 (Windows Subsystem for Linux) | Not officially tested |

The configuration script [`config_cmaq.csh`](config_cmaq.csh#L12-L14) was developed and tested on Red Hat Linux. The build system detects the operating system using `uname -s` and `uname -r` commands to construct platform-specific library paths.

**Shell requirement:** CMAQ build and run scripts use **C-shell (csh/tcsh)** syntax. Your system must have csh installed and accessible. Verify with `which csh` or `echo $SHELL`.

Sources: [config_cmaq.csh](config_cmaq.csh#L12-L14), [CMAQ_UG_tutorial_configure_linux_environment.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_configure_linux_environment.md#L14-L16)

## Software Requirements

CMAQ compilation requires a specific toolchain installed in dependency order. The following diagram illustrates the build dependency chain:

```mermaid
graph TD
    A[Fortran/C Compiler] --> B[MPI Library]
    B --> C[netCDF-C]
    C --> D[netCDF-Fortran]
    D --> E[I/O API 3.2]
    E --> F[CMAQ Build System]
    F --> G[CCTM Executable]
    F --> H[PREP Tools]
    F --> I[POST Tools]
    
    style A fill:#e1f5fe
    style E fill:#fff3e0
    style G fill:#e8f5e9
    style H fill:#e8f5e9
    style I fill:#e8f5e9
```

### Compilers

CMAQ supports three compiler suites. The CMAQ team recommends using a **single compiler suite** for all libraries and the model itself. Mixing compilers (e.g., Intel for netCDF-C and GCC for netCDF-Fortran) can cause unexpected runtime errors.

| **Compiler** | **Tested Versions** | **Fortran Wrapper** | **C Compiler** | **Optimization Flags** |
|:---|:---|:---|:---|:---|
| Intel | 18.0, 21.4, 20.2, 2024 | `mpiifort` | `icc` | `-O3 -fno-alias -mp1 -fp-model source -xHost` |
| GNU (GCC) | 6.1.0, 9.1, 11.4, 12.2 | `mpifort` | `gcc` | `-O3 -funroll-loops -ftree-vectorize` |
| PGI/NVHPC | 17.4, 21.9, 22.11 | `mpifort` | `pgcc` | `-O3` |

**Compiler selection guidance:** Intel compilers generally provide the best performance for production runs. GCC is recommended for users without access to commercial licenses. The configuration script [`config_cmaq.csh`](config_cmaq.csh#L58-L150) defines compiler-specific flags for each suite.

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L46-L54), [config_cmaq.csh](config_cmaq.csh#L58-L150)

### MPI (Message Passing Interface)

CMAQ is primarily an MPI-based parallel system. All major components (CCTM, MCIP, ICON, BCON, Combine) require an MPI implementation.

| **MPI Implementation** | **Tested Versions** | **Library Flag** |
|:---|:---|:---|
| Intel MPI | 2017.0, 21.4 | `-lmpi` |
| OpenMPI | 2.1.0, 4.0.1, 4.1.4 | `-lmpi` |
| MVAPICH2 | 2.3.1 | `-lmpich` |
| MPICH | 3.3.1 | `-lmpich` |

The MPI library must be compiled with the same Fortran compiler you intend to use for CMAQ. For example, if using GCC 9.1, install OpenMPI 4.0.1 compiled with GCC 9.1.

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L56-L62), [config_cmaq.csh](config_cmaq.csh#L185-L186)

### netCDF Libraries

All CMAQ input and output files use the netCDF format. You must install **both netCDF-C and netCDF-Fortran** libraries. These should be installed in order: netCDF-C first, then netCDF-Fortran linked against the C library.

| **Library** | **Tested Versions** | **Installation Order** |
|:---|:---|:---|
| netCDF-C | 4.7.0, 4.8.1 | First |
| netCDF-Fortran | 4.4.5, 4.5.4 | Second (depends on netCDF-C) |

**Critical requirement:** Build netCDF-C **with netCDF-4/HDF5 compression enabled** (`--enable-netcdf-4`). Many CMAQ benchmark datasets (including CRACMM and MEGAN inputs) use compressed netCDF-4 files. Building without this feature produces the error: *"Attempt to use feature that was not turned on when netCDF was built."*

For WRF-CMAQ coupled simulations, netCDF-C and netCDF-Fortran libraries must be combined into a single directory, as WRF's configure script expects them together.

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L64-L70), [CMAQ_UG_tutorial_build_library_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_build_library_gcc.md#L60-L68), [CMAQ_UG_tutorial_WRF-CMAQ_Benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_WRF-CMAQ_Benchmark.md#L32-L42)

### I/O API Library

The I/O API (Input/Output Applications Programming Interface) provides the interface between netCDF and CMAQ. CMAQv5.5 requires **I/O API version 3.2, tagged 20200828**.

| **I/O API Variant** | **Use Case** | **Memory Impact** |
|:---|:---|:---|
| Standard (basic) | Default CMAQ runs | Baseline |
| Large | DDM-3D, ISAM, extensive diagnostics | Increased memory footprint |

The I/O API must be built with **OpenMP disabled**, as CMAQ does not support OpenMP threading. During I/O API compilation, comment out these lines in `Makeinclude.Linux2_x86_64gfort`:

```
OMPFLAGS = # -fopenmp
OMPLIBS = # -fopenmp
```

For Intel compiler builds, also remove the `-Bstatic` flag from `Makeinclude.Linux2_x86_64ifort`.

**Library verification:** The [`config_cmaq.csh`](config_cmaq.csh#L218-L232) script validates that the following files exist before allowing CMAQ compilation:
- `$NETCDF_DIR/lib/libnetcdf.a`
- `$NETCDFF_DIR/lib/libnetcdff.a`
- `$IOAPI_DIR/lib/libioapi.a`
- `$IOAPI_DIR/lib/m3utilio.mod`

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L72-L110), [config_cmaq.csh](config_cmaq.csh#L218-L232)

## Python Tools Requirements

The PYTOOLS directory contains Python-based preprocessing and postprocessing utilities (e.g., `shp2cmaq` for shapefile conversion, `dmschlo` for DMS/Chlorine processing). These tools operate independently of the Fortran build system.

| **Requirement** | **Minimum Version** | **Purpose** |
|:---|:---|:---|
| Python | 3.6+ | Runtime environment |
| numpy | 1.19.5+ | Array operations |
| pandas | 1.1.5+ | Data manipulation |
| xarray | 0.16.2+ | netCDF handling |
| netCDF4 | 1.5.4+ | netCDF file I/O |
| matplotlib | 3.3+ | Plotting |
| scipy | 1.5.4+ | Scientific computing |
| pyproj | 2.6+ | Coordinate transformations |
| cdo | 1.5.3 | Climate Data Operators binding |

**Installation methods:** Use either pip (`pip install -r requirements.txt`) or conda (`conda env create -f environment.yml`). The conda environment is named `cmaqpy` and includes JupyterLab for interactive analysis.

Sources: [PYTOOLS/install/requirements.txt](PYTOOLS/install/requirements.txt#L1-L14), [PYTOOLS/install/environment.yml](PYTOOLS/install/environment.yml#L1-L23), [PYTOOLS/install/README.md](PYTOOLS/install/README.md#L1-L81)

## Optional Software

The following tools are not required for compilation or execution but are valuable for development, debugging, and output analysis.

| **Software** | **Category** | **Purpose** |
|:---|:---|:---|
| **Git** | Version control | Clone repository, manage branches |
| **VERDI** | Visualization | Graphical analysis of netCDF gridded data |
| **PAVE** | Visualization | Environmental data analysis and visualization |
| **IDV** | Visualization | 3-D graphical analysis of netCDF data |
| **I/O API Tools** | Postprocessing | Manipulate I/O API/netCDF format data |
| **netCDF Tools** | Postprocessing | Manipulate netCDF format data |
| **GDB** | Debugging | GNU Fortran debugger |
| **IDB** | Debugging | Intel Fortran debugger |
| **PGDBG/PGPROF** | Debugging/Profiling | PGI Fortran debugger and profiler |

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L116-L140), [README.md](README.md#L56-L62)

## Cloud Deployment

CMAQ is compatible with cloud service providers (CSPs), offering on-demand HPC resources without dedicated infrastructure investment.

| **Cloud Platform** | **Resource** | **Description** |
|:---|:---|:---|
| Amazon Web Services (AWS) | [pcluster-cmaq](https://pcluster-cmaq.readthedocs.io/) | CMAS Center tutorial for AWS ParallelCluster |
| AWS | Benchmark data | Input/output data hosted on S3 |

Cloud deployment advantages include access to scalable compute resources, pre-configured software stacks, and archived benchmark datasets for validation.

Sources: [CMAQ_UG_tutorial_configure_linux_environment.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_configure_linux_environment.md#L20-L32), [README.md](README.md#L70-L72)

## WRF-CMAQ Coupled Model Requirements

Running the two-way coupled WRF-CMAQ system requires additional considerations:

- **WRF compatibility:** WRF versions 4.4 to 4.5.1 are supported
- **netCDF requirement:** netCDF-C and netCDF-Fortran must be combined into a single directory
- **Architecture setting:** `WRF_ARCH` must be set appropriately (e.g., `34` for GNU dmpar on Linux x86_64)
- **Tested configurations:** CB6r5 and CRACMMv1 mechanisms with M3DRY dry deposition

Sources: [README.md](README.md#L30-L32), [CMAQ_UG_tutorial_WRF-CMAQ_Benchmark.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_WRF-CMAQ_Benchmark.md#L44-L58)

## Installation Validation

After installing all prerequisites, validate your environment using this checklist:

1. Verify C-shell availability: `which csh`
2. Confirm compiler is accessible: `which mpifort` and `which gcc` (or `icc`, `pgcc`)
3. Check MPI installation: `mpirun --version`
4. Verify netCDF libraries: `nc-config --all` and `nf-config --all`
5. Confirm I/O API build: Check for `libioapi.a` and `m3utilio.mod`
6. Run [`config_cmaq.csh`](config_cmaq.csh): `source config_cmaq.csh gcc` — should complete without errors
7. Execute the [benchmark tutorial](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md) to validate the complete toolchain

## Recommended Reading Progression

Continue through the system setup sequence:

1. **[Hardware and Software Prerequisites](3-hardware-and-software-prerequisites)** (current page)
2. **[Compiler Configuration and Build System](4-compiler-configuration-and-build-system)** — detailed build workflow
3. **[Library Dependencies (I/O API, netCDF, MPI)](5-library-dependencies-i-o-api-netcdf-mpi)** — library installation guides
4. **[Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough)** — validate your installation