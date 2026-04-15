The CMAQ modeling system uses a **two-stage build architecture** that separates compiler configuration from source compilation. At the foundation sits `config_cmaq.csh`, a centralized environment setup script that defines compiler paths, optimization flags, and library locations for all supported compiler families. Building upon this foundation is the **bldmake utility** — a Fortran-based build generator that reads declarative configuration files and produces compiler-specific Makefiles. Understanding this separation is essential for successfully compiling any CMAQ component.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L60), [UTIL/bldmake/README.md](UTIL/bldmake/README.md#L1-L10)

## Supported Compiler Families

CMAQ supports three compiler families, each with distinct toolchains and optimization strategies. The compiler is selected by passing its identifier as an argument to any build script:

```
./bldit_cctm.csh intel    # Intel compilers
./bldit_cctm.csh gcc      # GNU compilers
./bldit_cctm.csh pgi      # Portland Group compilers
```

| Compiler | Fortran | C | Optimization Flags | Debug Flags |
|----------|---------|---|-------------------|-------------|
| **intel** | `mpiifort` | `icc` | `-O3 -fno-alias -mp1 -fp-model source -ftz -simd -align all -xHost` | `-O0 -g -check bounds -check uninit -fpe0` |
| **gcc** | `mpifort` | `gcc` | `-O3 -funroll-loops -ftree-vectorize -ftree-loop-if-convert` | `-Wall -O0 -g -fcheck=all -ffpe-trap=invalid,zero,overflow` |
| **pgi** | `mpifort` | `pgcc` | `-O3` | `-O0 -g -Mbounds -Mchkptr -traceback -Ktrap=fp` |

Each compiler family defines fixed-form and free-form Fortran flags separately. For Intel, fixed-form uses `-fixed -132` while free-form uses `-free`. For GCC, fixed-form uses `-ffixed-form -ffixed-line-length-132` while free-form uses `-ffree-form -ffree-line-length-none`. OpenMP is explicitly **not supported** across all compiler configurations in CMAQ.

Sources: [config_cmaq.csh](config_cmaq.csh#L62-L145)

## Build Architecture Overview

The compilation process follows a deterministic pipeline where configuration files drive automatic Makefile generation, which then invokes the compiler. This design isolates users from the complexity of managing hundreds of source files across dozens of modules.

```mermaid
flowchart TD
    A[config_cmaq.csh] -->|sets env vars| B[compiler, flags, lib paths]
    B --> C[bldit_*.csh script]
    C -->|creates| D[.cfg configuration file]
    D --> E[bldmake utility]
    E -->|generates| F[Makefile]
    F -->|compiles| G[executable .exe]
    
    H[chemmech utility] -->|generates| I[RXNS_DATA_MOD.F90]
    I --> E
    
    style A fill:#e1f5fe
    style E fill:#fff3e0
    style G fill:#e8f5e9
```

The **bldmake utility** (located in `UTIL/bldmake/src/`) is a Fortran program that parses `.cfg` files to determine which source modules to include, what compiler flags to apply, and which libraries to link. It then generates a complete Makefile and optionally invokes `make` to compile the executable. The utility handles module dependency resolution automatically, ensuring that files are compiled in the correct order.

Sources: [UTIL/bldmake/src/bldmake.f](UTIL/bldmake/src/bldmake.f#L60-L95), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L710-L760)

## Configuration Script: config_cmaq.csh

The `config_cmaq.csh` script is the **single source of truth** for compiler and library settings. When sourced by any build script, it performs several critical operations:

1. **Sets the compiler identity** from command-line arguments or inherited environment variables
2. **Defines library paths** for I/O API, netCDF (C and Fortran), and MPI
3. **Creates symbolic links** to library directories under `$CMAQ_HOME/lib/<architecture>/<compiler>/`
4. **Validates library existence** — aborts if `libnetcdf.a`, `libnetcdff.a`, or `libioapi.a` are missing
5. **Generates the execution ID** string used to name build directories

The script accepts one or two arguments: the compiler name (`intel`, `gcc`, or `pgi`) and optionally a version suffix. The `compilerString` variable combines these into identifiers like `intel` or `gcc13`.

```csh
# Usage examples
./config_cmaq.csh intel           # compilerString = "intel"
./config_cmaq.csh gcc 13          # compilerString = "gcc13"
```

Library paths are constructed systematically under `$CMAQ_HOME/lib/<system_arch>/<compilerString>/` with subdirectories for `mpi/`, `netcdf/`, `netcdff/`, and `ioapi/`. The script creates symbolic links from user-specified library locations to this standardized layout, ensuring consistent library resolution across all components.

Sources: [config_cmaq.csh](config_cmaq.csh#L150-L250)

## The Build Script Pattern

Every CMAQ component follows an identical build script structure, exemplified by `CCTM/scripts/bldit_cctm.csh`. Understanding this pattern allows you to build any component or create build scripts for new tools.

```mermaid
flowchart LR
    A[Parse compiler arg] --> B[Source config_cmaq.csh]
    B --> C[Set module selections]
    C --> D[Create BLD directory]
    D --> E[Generate .cfg file]
    E --> F[Run bldmake]
    F --> G[Rename Makefile]
    G --> H[Produce .exe]
```

Key configurable options within build scripts include:

| Option | Purpose | Default |
|--------|---------|---------|
| `CompileBLDMAKE` | Recompile bldmake from source | Enabled |
| `CopySrc` | Copy source files into build directory | Enabled |
| `ParOpt` | Build parallel (MPI) executable | Enabled |
| `Debug_CCTM` | Compile with debug flags | Disabled |
| `build_mech` | Build chemical mechanism via chemmech | Disabled |
| `ISAM_CCTM` | Enable Integrated Source Apportionment | Disabled |
| `DDM3D_CCTM` | Enable Decoupled Direct Method | Disabled |
| `build_twoway` | Build WRF-CMAQ coupled model | Disabled |

The build directory name encodes all configuration choices. For example: `BLD_CCTM_v55_intel_cb6r5_ae7_aq_m3dry` indicates a standard build with Intel compiler, CB6R5 mechanism, and M3DRY deposition. A debug build appends `_debug` to this name.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L28-L80)

## Configuration File (.cfg) Structure

The `.cfg` file is a **declarative specification** that bldmake parses to generate a Makefile. Each line defines a single property using a `key value;` syntax. The build script constructs this file programmatically, but understanding its structure helps diagnose build issues.

```
model        CCTM_v55.exe;
repo        /path/to/CCTM/src;
sha_ID      abc1234567;
mechanism   cb6r5_ae7_aq;
lib_base    /path/to/lib/Linux/intel;
lib_1       ioapi/lib;
lib_2       ioapi/include_files;
lib_3       "mpi -I.";
cpp_flags   "-Dparallel -Dm3dry_opt -DSUBST_...";
f_compiler  mpiifort;
fstd        "-O3 -fno-alias -mp1 -fp-model source";
dbg         "-O0 -g -check bounds -check uninit";
f_flags     "-fixed -132";
f90_flags   "-free";
c_compiler  icc;
c_flags     "-O2 -DFLDMN -I";
link_flags  "";
ioapi       "-lioapi";
netcdf      "-lnetcdf";
netcdff     "-lnetcdff";
mpich       "-lmpi";
Module STENEX/se;
Module PARIO;
Module par/mpi;
Module driver;
Module grid/cartesian;
...
```

The `Module` directives tell bldmake which source subdirectories to include. Each module path is relative to the repository root and maps to a directory under `CCTM/src/`. The bldmake utility traverses these directories, discovers source files (`.F`, `.f`, `.c`, `.F90`, `.f90`), resolves Fortran `USE` dependencies, and writes the correct compilation order into the generated Makefile.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L430-L700), [UTIL/bldmake/src/cfg_module.f](UTIL/bldmake/src/cfg_module.f#L35-L45)

## Parallel vs Serial Compilation

CMAQ supports both **MPI-parallel** and **serial** executables, controlled by the `ParOpt` flag in build scripts. This choice affects multiple configuration layers simultaneously:

| Aspect | Parallel (`ParOpt` set) | Serial (`ParOpt` unset) |
|--------|------------------------|------------------------|
| STENEX module | `STENEX/se` | `STENEX/noop` |
| PAR module | `par/mpi` | `par/par_noop` |
| Preprocessor flag | `-Dparallel` | *(none)* |
| MPI library | `-lmpi` linked | *(not linked)* |
| PARIO module | Included | *(excluded)* |
| MPI include | `mpif.h` resolved | *(none)* |

The STENEX (stencil exchange) layer provides an abstraction that allows the same scientific code to run in both modes. In parallel mode, STENEX handles inter-process communication for halo exchanges and global reductions. In serial mode, it becomes a no-op layer that performs local operations. This design enables scientific code to remain portable across execution modes.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L260-L295)

## Chemical Mechanism Compilation

Chemical mechanisms require **preprocessing** before they can be compiled into CMAQ. The `chemmech` utility in `UTIL/chemmech/` transforms mechanism definition files into Fortran modules that encode species, reactions, and rate constants. This is a distinct step from the main CMAQ compilation.

```mermaid
flowchart TD
    A[mech_*.def mechanism file] --> B[chemmech utility]
    C[Species namelist .nml files] --> B
    B --> D[RXNS_DATA_MOD.F90]
    B --> E[RXNS_FUNC_MOD.F90]
    D --> F[bldmake includes mechanism module]
    E --> F
    F --> G[CCTM executable]
```

The `bldit_mech.csh` script orchestrates mechanism compilation. It reads the mechanism definition file, species namelists (gas, aerosol, nonreactive, tracer), and an optional mapping routine, then produces the Fortran modules needed by CCTM. When the `build_mech` flag is enabled in `bldit_cctm.csh`, mechanism compilation runs automatically before the main CCTM build.

Available gas-phase chemistry solvers include **EBI** (Explicit Block Implicit, mechanism-specific optimized solver), **ROS3** (Rosenbrock generalized solver), and **SMVGEAR** (Gear method with sparse matrix vector). The EBI solver requires mechanism-specific precomputed tables, making it faster but less flexible than the generalized solvers.

Sources: [CCTM/scripts/bldit_mech.csh](CCTM/scripts/bldit_mech.csh#L30-L70), [UTIL/chemmech/README.md](UTIL/chemmech/README.md#L1-L80), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L150-L175)

## Build Directory Layout

After a successful build, the build directory contains all compiled artifacts organized for reproducibility:

```
CCTM/scripts/BLD_CCTM_v55_intel_cb6r5_ae7_aq_m3dry/
├── CCTM_v55.cfg          # Configuration file used for this build
├── Makefile              # Symlink to compiler-specific Makefile
├── Makefile.intel        # Generated Makefile for Intel compiler
├── CCTM_v55.exe          # Final executable
└── *.o                   # Object files from compilation
```

The Makefile is renamed to include the compiler string (e.g., `Makefile.intel`) and a symlink named `Makefile` points to it. This convention allows multiple compiler-specific Makefiles to coexist in the same build directory.

Sources: [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L770-L800)

## Library Dependencies

The build system requires three external libraries, all of which must be compiled with the **same compiler family** as CMAQ:

- **I/O API** (versions 3.2 or later) — Provides the M3IO file format and scientific data I/O routines
- **netCDF-C** — Core netCDF library for C
- **netCDF-Fortran** — Fortran bindings for netCDF (required separately from netCDF-C in modern installations)
- **MPI** — Message Passing Interface library (required only for parallel builds)

The `config_cmaq.csh` script validates these libraries at configuration time. If any required library file is missing, the script terminates with a specific error message identifying the missing component. Library paths must be set in the compiler-specific `switch` block within `config_cmaq.csh` before building any component.

Sources: [config_cmaq.csh](config_cmaq.csh#L215-L240)

## Troubleshooting Build Issues

When builds fail, the error typically originates from one of three layers. Identifying the layer directs you to the correct resolution path:

| Symptom | Likely Cause | Resolution |
|---------|-------------|------------|
| `ERROR: libnetcdf.a does not exist` | Library paths not configured in `config_cmaq.csh` | Set `NETCDF_LIB_DIR` for your compiler |
| `Cannot open FILE [Makefile]` | bldmake cannot write to build directory | Check directory permissions |
| `failure in bldmake` | Invalid module path in `.cfg` file | Verify `Module` directives point to existing directories |
| `Compiler XXX not found` | Unsupported compiler argument | Use `intel`, `gcc`, or `pgi` |
| Link errors with `m3utilio.mod` | I/O API module files not in expected location | Set `IOAPI_INCL_DIR` to directory containing `.mod` files |

For detailed compilation diagnostics, enable `Debug_CCTM` in the build script to compile with debug flags. This produces executables with bounds checking and initialization traps that help identify runtime issues in scientific code. To generate only a Makefile without compiling, enable the `MakeFileOnly` flag — this is useful for inspecting the generated build rules.

Sources: [config_cmaq.csh](config_cmaq.csh#L215-L240), [CCTM/scripts/bldit_cctm.csh](CCTM/scripts/bldit_cctm.csh#L35-L50)

## Next Steps

After configuring your compiler and building CMAQ, proceed to **[Library Dependencies (I/O API, netCDF, MPI)](5-library-dependencies-i-o-api-netcdf-mpi)** for detailed library installation instructions, or move directly to **[Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough)** to run your first simulation with the compiled executable.