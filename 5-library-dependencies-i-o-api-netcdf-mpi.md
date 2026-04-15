The Community Multiscale Air Quality (CMAQ) modeling system depends on three foundational external libraries that enable scientific data processing, file I/O, and parallel computation. Understanding these dependencies is essential before attempting to build or modify CMAQ. This page explains what each library does, how they interact, and how to configure them correctly for your system.

## Dependency Architecture Overview

CMAQ's library architecture follows a layered design where each library serves a distinct purpose in the data processing pipeline. The diagram below illustrates how these libraries connect to CMAQ's internal modules:

```mermaid
graph TB
    subgraph "CMAQ Application Layer"
        CCTM[CCTM Chemistry Transport Model]
        MCIP[MCIP Meteorology Preprocessor]
        ICON[ICON Initial Conditions]
        BCON[BCON Boundary Conditions]
    end
    
    subgraph "I/O Abstraction Layer"
        IOAPI[I/O API Library<br/>libioapi.a]
        STENEX[STENEX<br/>Stencil Exchange]
        PARIO[PARIO<br/>Parallel I/O]
    end
    
    subgraph "Data Format Layer"
        NETCDF_C[netCDF-C Library<br/>libnetcdf.a]
        NETCDF_F[netCDF-Fortran Library<br/>libnetcdff.a]
        PNETCDF[Parallel netCDF<br/>Optional: libpnetcdf.a]
    end
    
    subgraph "Parallel Communication Layer"
        MPI[MPI Library<br/>libmpi.a / libmpich.a]
    end
    
    CCTM --> IOAPI
    MCIP --> IOAPI
    ICON --> IOAPI
    BCON --> IOAPI
    
    CCTM --> STENEX
    STENEX --> MPI
    
    CCTM --> PARIO
    PARIO --> IOAPI
    
    IOAPI --> NETCDF_C
    IOAPI --> NETCDF_F
    PARIO -.-> PNETCDF
    
    NETCDF_F --> NETCDF_C
    
    style IOAPI fill:#e1f5fe
    style NETCDF_C fill:#f3e5f5
    style NETCDF_F fill:#f3e5f5
    style MPI fill:#fff3e0
```

The **I/O API** acts as the primary abstraction layer between CMAQ's Fortran code and the underlying file formats. The **netCDF libraries** provide the actual data storage mechanism. **MPI** enables distributed-memory parallel execution across multiple processors.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L50), [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L1-L165)

## Core Library Roles

### I/O API (Input/Output Application Programming Interface)

The I/O API library serves as CMAQ's universal file interface. Rather than calling netCDF functions directly, CMAQ modules use I/O API routines like `M3OPEN`, `M3READ`, and `M3WRITE` to access data files. This abstraction provides several advantages:

- **Unified interface**: The same I/O API calls work for both sequential and parallel execution modes
- **Grid-aware operations**: Built-in understanding of Models-3 grid structures (lamert conformal, polar stereographic, mercator projections)
- **Automatic metadata handling**: File headers, variable attributes, and coordinate systems are managed transparently

The library must be compiled with the **same Fortran compiler** used for CMAQ. Mismatched compilers between I/O API and the application will cause linking failures or runtime errors. Configuration requires setting both library and include file paths:

| Environment Variable | Purpose | Example Value |
|---------------------|---------|---------------|
| `IOAPI_LIB_DIR` | Path to compiled library | `/usr/local/apps/ioapi-3.2/intel-21.4/lib` |
| `IOAPI_INCL_DIR` | Path to include files | `/usr/local/apps/ioapi-3.2/intel-21.4/include_files` |
| `ioapi_lib` | Linker flag | `-lioapi` |

Sources: [config_cmaq.csh](config_cmaq.csh#L64-L66), [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L82-L112), [pio_init.f](CCTM/src/PARIO/pio_init.f#L150-L152)

### netCDF Libraries (Network Common Data Form)

CMAQ uses netCDF for all gridded input and output files. The library exists in two components that must be installed together:

| Component | Library File | Purpose |
|-----------|--------------|---------|
| netCDF-C | `libnetcdf.a` | Core C library, handles file format and data structures |
| netCDF-Fortran | `libnetcdff.a` | Fortran bindings, provides `USE netcdf` interface |

The netCDF-Fortran library depends on netCDF-C, so **netCDF-C must be installed first**. CMAQ's build system expects both libraries to be available and validates their presence during configuration:

```
# Validation performed in config_cmaq.csh
if ( ! -e $NETCDF_DIR/lib/libnetcdf.a ) then 
    echo "ERROR: libnetcdf.a does not exist..."
    exit
endif
if ( ! -e $NETCDFF_DIR/lib/libnetcdff.a ) then
    echo "ERROR: libnetcdff.a does not exist..."
    exit
endif
```

Source files access netCDF through the Fortran 90 interface module:

```fortran
USE netcdf
...
rcode = nf90_inq_varid (cdfid, var, id_data)
rcode = nf90_get_var (cdfid, id_data, dum3d, start=(/1,1,1,it/), count=(/nx,ny,nz,1/))
```

This pattern appears in preprocessing tools like MCIP where direct netCDF access is needed for reading WRF output files.

Sources: [config_cmaq.csh](config_cmaq.csh#L222-L233), [netcdf_io_mod.f90](PREP/mcip/src/netcdf_io_mod.f90#L42-L53), [Makefile](PREP/mcip/src/Makefile#L33-L37)

### MPI (Message Passing Interface)

MPI enables CMAQ to run on multiple processors simultaneously by distributing the computational domain across processing elements. The STENEX (Stencil Exchange) library provides an abstraction layer over raw MPI calls, allowing CMAQ to compile for either parallel or serial execution from the same source code:

```fortran
! MPI initialization in mpcomm_init.F
include 'mpif.h'
CALL MPI_INIT( FLAG )
CALL MPI_COMM_SIZE( MPI_COMM_WORLD, NPROCS, FLAG )
CALL MPI_COMM_RANK( MPI_COMM_WORLD, MYPE, FLAG )
```

CMAQ supports multiple MPI implementations:

| Implementation | Library Flag | Typical Use Case |
|----------------|--------------|------------------|
| MPICH | `-lmpich` | General-purpose clusters |
| MVAPICH2 | `-lmvapich` | InfiniBand networks |
| OpenMPI | `-lmpi` | HPC environments |
| Intel MPI | `-lmpi` | Intel compiler suites |

The build script validates that parallel I/O (`build_parallel_io`) requires MPI to be enabled first, since parallel file operations depend on MPI communicators.

Sources: [mpcomm_init.F](CCTM/src/par/mpi/mpcomm_init.F#L62-L83), [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L241-L260), [config_cmaq.csh](config_cmaq.csh#L67-L68)

## Library Dependency Chain

The installation order matters because each library may depend on the previous one during compilation:

```mermaid
flowchart LR
    MPI[(MPI Library)] --> NETCDF_C[(netCDF-C)]
    NETCDF_C --> NETCDF_F[(netCDF-Fortran)]
    NETCDF_F --> IOAPI[(I/O API)]
    IOAPI --> CMAQ[(CMAQ Build)]
    
    style MPI fill:#fff3e0
    style NETCDF_C fill:#f3e5f5
    style NETCDF_F fill:#f3e5f5
    style IOAPI fill:#e1f5fe
    style CMAQ fill:#e8f5e9
```

This chain reflects actual compile-time dependencies:
- **netCDF-C** can optionally use MPI for parallel I/O support
- **netCDF-Fortran** requires netCDF-C headers and libraries
- **I/O API** requires both netCDF-C and netCDF-Fortran, and optionally MPI for the "large" or "mpi" configuration modes

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L60-L80)

## Compiler Compatibility Matrix

CMAQ's configuration script (`config_cmaq.csh`) defines three supported compiler families. Each requires matching library builds:

| Compiler | Fortran Command | C Command | Library Suffix Pattern |
|----------|-----------------|-----------|------------------------|
| Intel | `mpiifort` | `icc` | `_intel` |
| PGI/NVIDIA | `mpifort` | `pgcc` | `_pgi` |
| GNU (gcc) | `mpifort` | `gcc` | `_gcc` |

The configuration establishes separate library directories for each compiler to prevent accidental mixing:

```csh
# Intel compiler configuration (config_cmaq.csh lines 62-77)
setenv IOAPI_INCL_DIR   ioapi_inc_intel
setenv IOAPI_LIB_DIR    ioapi_lib_intel
setenv NETCDF_LIB_DIR   netcdf_lib_intel
setenv NETCDFF_LIB_DIR  netcdff_lib_intel
setenv MPI_INCL_DIR     mpi_incl_intel
setenv MPI_LIB_DIR      mpi_lib_intel
```

**Critical rule**: Never mix compiler suites when building the dependency chain. Using Intel compilers for netCDF-C and GCC for netCDF-Fortran will cause linking failures due to incompatible name mangling and runtime library expectations.

Sources: [config_cmaq.csh](config_cmaq.csh#L55-L115), [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L69-L74)

## Build System Integration

The CMAQ build system uses environment variables to locate libraries and construct linker commands. The configuration flow proceeds as follows:

```mermaid
flowchart TD
    A[User runs: bldit_cctm.csh intel] --> B[Source config_cmaq.csh]
    B --> C{Set compiler variables}
    C --> D[myFC = mpiifort]
    C --> E[IOAPI_LIB_DIR = ioapi_lib_intel]
    C --> F[NETCDF_DIR = netcdf_lib_intel]
    
    B --> G[Validate library existence]
    G --> H{libnetcdf.a exists?}
    H -->|No| I[ERROR: exit]
    H -->|Yes| J{libnetcdff.a exists?}
    J -->|No| I
    J -->|Yes| K{libioapi.a exists?}
    K -->|No| I
    K -->|Yes| L[Generate .cfg file]
    
    L --> M[Run BLDMAKE utility]
    M --> N[Create Makefile with library paths]
    N --> O[Compile and link CCTM executable]
    
    style I fill:#ffebee
    style O fill:#e8f5e9
```

The generated configuration file (e.g., `CCTM_v55_intel.cfg`) contains library specifications that BLDMAKE uses to construct the final link command:

```
lib_base    /root/work_project/CMAQ/lib/x86_64intel;
lib_1       ioapi/lib;
lib_2       ioapi/include_files;
lib_3       "mpi -I.";
ioapi       "-lioapi";
netcdf      "-lnetcdf";
netcdff     "-lnetcdff";
mpich       "-lmpi";
```

Sources: [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L462-L518), [config_cmaq.csh](config_cmaq.csh#L222-L244)

## Parallel vs Serial Build Configuration

CMAQ can be compiled for either parallel (MPI) or serial execution. The build script toggles this via the `ParOpt` variable, which changes library linking and source module selection:

| Configuration | `ParOpt` Set? | MPI Library Linked | STENEX Module | PARIO Module |
|---------------|---------------|-------------------|---------------|--------------|
| Parallel | Yes | `-lmpi` | `STENEX/se` | `PARIO` |
| Serial | No | None | `STENEX/noop` | Disabled |

In serial mode, the "noop" (no-operation) implementations of STENEX provide stub functions that satisfy the interface without performing any communication. This allows the same source code to compile for single-processor testing.

Sources: [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L262-L287), [bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L512-L518)

## I/O API Variants

CMAQ supports two I/O API configurations that affect memory allocation and file handling capacity:

| Variant | Max Variables | Use Case | Download |
|---------|---------------|----------|----------|
| Standard (basic) | 1024 | Typical CMAQ runs with standard output | GitHub repository |
| Large | 4096 | CMAQ-ISAM, CMAQ-DDM3D, or full diagnostic output | CMAS Center |

The "large" variant increases the `MAXVARS` parameter in `PARMS3.EXT`, requiring additional memory during both compilation and runtime. Users should select the variant based on their output requirements:

- Use **standard** for basic concentration and deposition files
- Use **large** when running ISAM (source apportionment), DDM-3D (sensitivity analysis), or enabling all optional diagnostic outputs

Sources: [CMAQ_UG_ch03_preparing_compute_environment.md](DOCS/Users_Guide/CMAQ_UG_ch03_preparing_compute_environment.md#L108-L130)

## Common Configuration Errors

| Error Message | Root Cause | Resolution |
|---------------|------------|------------|
| `libnetcdf.a does not exist` | netCDF-C library not found at expected path | Verify `NETCDF_LIB_DIR` points to correct location |
| `libnetcdff.a does not exist` | netCDF-Fortran library missing | Install netCDF-Fortran separately from netCDF-C |
| `libioapi.a does not exist` | I/O API not compiled | Build I/O API with matching compiler |
| `m3utilio.mod does not exist` | I/O API module files not in include path | Verify `IOAPI_INCL_DIR` contains `.mod` files |
| Linker errors with `undefined reference to nf90_*` | netCDF-Fortran not linked | Add `-lnetcdff` before `-lnetcdf` in link order |
| Runtime error: `M3OPEN failed` | I/O API cannot find netCDF libraries at runtime | Ensure `LD_LIBRARY_PATH` includes netCDF lib directory |

The netCDF link order matters: `-lnetcdff` must precede `-lnetcdff` because the Fortran library depends on the C library. Reversing this order causes undefined symbol errors during linking.

Sources: [config_cmaq.csh](config_cmaq.csh#L222-L244), [Makefile](PREP/mcip/src/Makefile#L36-L37)

## Verification Checklist

Before proceeding to build CMAQ, verify each library:

1. **MPI**: Run `mpirun --version` to confirm installation
2. **netCDF-C**: Check for `/path/to/lib/libnetcdf.a` and `/path/to/include/netcdf.h`
3. **netCDF-Fortran**: Check for `/path/to/lib/libnetcdff.a` and `/path/to/include/netcdf.mod`
4. **I/O API**: Check for `/path/to/lib/libioapi.a` and `/path/to/include_files/m3utilio.mod`
5. **Compiler consistency**: Confirm all libraries were built with the same compiler family

Sources: [config_cmaq.csh](config_cmaq.csh#L222-L244)

## Next Steps

After configuring your library dependencies, proceed to:

- [Compiler Configuration and Build System](4-compiler-configuration-and-build-system) — Learn how CMAQ's build system uses these libraries
- [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough) — Run your first simulation with properly configured libraries
- [Model Input Data and Test Cases](7-model-input-data-and-test-cases) — Understand the netCDF file formats that these libraries enable

For detailed installation procedures, consult the official documentation referenced in [Hardware and Software Prerequisites](3-hardware-and-software-prerequisites).