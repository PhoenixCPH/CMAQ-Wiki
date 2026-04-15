This page defines the coding standards, module architecture patterns, and version control practices that govern CMAQ development. These guidelines ensure code consistency across a distributed contributor base and maintain the model's modular, object-oriented design principles. Understanding these conventions is essential before submitting contributions to the CMAQ repository.

## Version Control and Repository Structure

CMAQ uses **Git** for distributed version control, with the official repository hosted at `https://github.com/USEPA/CMAQ`. The repository follows a branching strategy where each official public release is stored as a branch, with the most recently released version always on `main`. Bug fixes accumulate on version-specific branches (e.g., `5.5+`).

Sources: [README.md](README.md#L1-L104), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L1-L161)

### Repository Organization

The CMAQ codebase is organized into six top-level directories, each containing component-specific source code and scripts:

| Directory | Purpose | Key Contents |
|-----------|---------|--------------|
| **CCTM** | Chemical Transport Model core | 3D-CTM source code organized by science process modules |
| **PREP** | Preprocessing tools | MCIP, ICON, BCON for meteorology and initial/boundary conditions |
| **POST** | Postprocessing tools | Combine, Site-Compare, metric calculators |
| **UTIL** | Build and utility programs | Bldmake build system, chemical mechanism generators |
| **PYTOOLS** | Python utilities | Shapefile converters, DMS/chlorine preprocessors |
| **DOCS** | Documentation | User Guide, Developer Guide, Release Notes, Tutorials |

Sources: [README.md](README.md#L56-L70), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L1-L161)

### Contribution Workflow

CMAQ follows a **Forking Workflow** for community contributions. Developers fork the repository, create feature branches, and submit pull requests for review.

```mermaid
flowchart LR
    A[Fork USEPA/CMAQ] --> B[Clone to local machine]
    B --> C[Create feature branch]
    C --> D[Develop and test code]
    D --> E[Commit changes locally]
    E --> F[Push to forked repo]
    F --> G[Create Pull Request]
    G --> H{EPA Code Review}
    H -->|Accepted| I[Merge to main]
    H -->|Changes requested| D
```

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L20-L45), [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md#L1-L19)

### Pull Request Requirements

Every pull request must include:

- **Contact information**: Developer name and institutional affiliation
- **Change type classification**: Bug fix, enhancement, new feature, or documentation
- **Description**: Clear explanation of the problem, solution, and required changes
- **Issue linkage**: Reference to the corresponding GitHub issue number
- **Impact summary**: Statement on whether results change and approximate runtime impact
- **Test documentation**: Domain, time period, and results of benchmark tests (e.g., BLDCHECK, SEBENCH)

Sources: [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md#L1-L19), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L65-L85)

## Module Architecture and Design Principles

CMAQ's architecture is built on **object-oriented concepts** adapted for Fortran, emphasizing modularity, encapsulation, and thin interfaces between science modules. These design patterns enable plug-and-play interchange of algorithms while preventing cross-module data dependencies.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L40-L75)

### The Thin Interface Pattern

The thin interface design eliminates global memory references across modules. Each science module operates independently, reading and interpolating its required data through the I/O API. This encapsulation ensures that modifications within one module cannot inadvertently affect others.

```mermaid
graph TD
    Driver[CMAQ_DRIVER] -->|Standardized arguments| SCIPROC[SCIPROC]
    SCIPROC -->|CGRID, JDATE, JTIME, TSTEP| VDIFF[VDIFF Module]
    SCIPROC -->|CGRID, JDATE, JTIME, TSTEP| CHEM[Chemistry Module]
    SCIPROC -->|CGRID, JDATE, JTIME, TSTEP| HADV[Horizontal Advection]
    SCIPROC -->|CGRID, JDATE, JTIME, TSTEP| ZADV[Vertical Advection]
    
    VDIFF -->|No shared state| DEPV[Deposition Module]
    VDIFF -->|No shared state| EMIS[Emissions Module]
    
    classDef module fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef driver fill:#fff3e0,stroke:#e65100,stroke-width:2px
    class Driver,SCIPROC driver
    class VDIFF,CHEM,HADV,ZADV,DEPV,EMIS module
```

Key principles:
- **No common blocks across modules** — all shared data flows through Fortran `USE` statements
- **No hidden data paths or "back doors"** — modules communicate only through defined interfaces
- **Independent data access** — each module reads its own input data via I/O API
- **Standardized calling signature** — all class-drivers accept `(CGRID, JDATE, JTIME, TSTEP)`

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L77-L95), [sciproc.F](CCTM/src/driver/sciproc.F#L76-L89)

### Global Name Data Tables

CMAQ implements data independence through **global INCLUDE files and Fortran modules** that encapsulate:

1. **Chemical mechanism data** — species counts, reaction parameters, molecular weights
2. **I/O API interface definitions** — logical file names, variable metadata
3. **Global modeling constants** — physical constants, unit conversion factors
4. **Cross-module parameters** — grid dimensions, time step configurations

This inheritance-based design enables code reuse while maintaining clear data provenance. The Bldmake build system processes configuration files to determine which INCLUDE files and modules are compiled into each executable.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L97-L120), [PCGRID_DEFN.F](CCTM/src/grid/cartesian/PCGRID_DEFN.F#L1-L114)

## Class-Driver Subroutine Template

Every science module in CMAQ is controlled by a **top-level class-driver routine** with a standardized signature. This pattern ensures consistent temporal integration, I/O handling, and process analysis integration across all modules.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L140-L165), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L1-L150)

### Standard Calling Signature

```fortran
SUBROUTINE MODULE_NAME ( CGRID, JDATE, JTIME, TSTEP )
```

| Argument | Type | Description |
|----------|------|-------------|
| `CGRID` | `REAL, POINTER` | Computational concentration grid array `(LCOL:HCOL, LROW:HROW, NLAYS, NSPCSD)` |
| `JDATE` | `INTEGER` | Current model date, coded `YYYYDDD` |
| `JTIME` | `INTEGER` | Current model time, coded `HHMMSS` |
| `TSTEP` | `INTEGER(3)` | Time step vector: `(1)=output step, (2)=sync step, (3)=two-way coupling step` |

Sources: [driver.F](CCTM/src/driver/driver.F#L120-L140), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L100-L120)

### Class-Driver Responsibilities

The class-driver subroutine must handle:

- **Temporal integration** — internal time steps are usually shorter than the CCTM synchronization step
- **I/O operations** — all reads and writes should occur at the class-driver level for timing control
- **First-time initialization** — use `LOGICAL, SAVE :: FIRSTIME = .TRUE.` patterns
- **Process Analysis hooks** — integrate IPR/IRR data collection when `LIPR` or `LIRR` flags are active

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L145-L165), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L115-L125)

## Coding Standards and Conventions

CMAQ supports both **Fortran 77** and **Fortran 90** conventions across its codebase. While the Fortran 90 compiler accepts legacy F77 syntax, new code should follow modern practices where possible.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L167-L200), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L90-L110)

### Naming Conventions

| Element | Convention | Examples |
|---------|-----------|----------|
| **Module files** | `UPPERCASE_DEFN.F` or `UPPERCASE_MOD.F` | `PCGRID_DEFN.F`, `BIDI_MOD.F` |
| **Subroutines** | `UPPERCASE` with descriptive names | `VDIFF`, `SCIPROC`, `M3EXIT` |
| **Variables** | Self-descriptive uppercase names | `NCELLS`, `JDATE`, `CGRID` |
| **Constants** | Uppercase with `PARAMETER` attribute | `NPRCS`, `MXCGRID` |
| **Logical flags** | `L` prefix for booleans | `LIPR`, `LIRR`, `FIRSTIME` |
| **Save variables** | `SAVE` attribute with clear intent | `WSTEP`, `PNAME` |

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L95-L105), [PA_DEFN.F](CCTM/src/procan/pa/PA_DEFN.F#L1-L177)

### Fortran Compatibility Guidelines

When writing code that must compile with both Fortran 77 and Fortran 90 compilers:

- **Line length**: Fortran 90 permits lines beyond 72 characters using `&` continuation; Fortran 77 does not. Use continuation characters for F77 compatibility
- **Fixed-form vs free-form**: Use `-fixed` compiler flags with proper continuation columns for legacy code; `-free` for modern Fortran 90+
- **IMPLICIT NONE**: Required in all subroutines and modules to catch typographic errors and undefined variables

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L167-L180), [config_cmaq.csh](config_cmaq.csh#L67-L90)

### Unit Standards

All input and output variables use **MKS units** (meters-kilograms-seconds) as standardized throughout the CMAQ system. Internal subroutine calculations may use convenient alternative units, but developers must document and implement all conversions at module boundaries.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L195-L205), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L105-L110)

## Documentation Requirements

Comprehensive documentation is critical for CMAQ's maintainability given its distributed development model. All source files must include structured header blocks and inline documentation.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L207-L235)

### Subroutine Header Structure

Every subroutine must include:

1. **EPA copyright banner** — standard permission notice (first 14 lines)
2. **Function description** — concise statement of purpose
3. **Preconditions** — required state before execution
4. **Subroutines/functions called** — dependency listing
5. **Revision history** — chronological log with author, date, and change description
6. **Technical references** — citations to peer-reviewed literature for algorithms

```fortran
!------------------------------------------------------------------------!
!  The Community Multiscale Air Quality (CMAQ) system software is in     !
!  continuous development... [copyright banner]                          !
!------------------------------------------------------------------------!

C:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
      SUBROUTINE VDIFF ( CGRID, JDATE, JTIME, TSTEP )

C-----------------------------------------------------------------------
C Function:
C   calculates and writes dry deposition.
C   calculates vertical diffusion

C Subroutines and Functions Called:
C   SEC2TIME, TIME2SEC, WRITE3, NEXTIME,
C   M3EXIT, EDDYX, TRI, MATRIX

C Revision History:
C   31 Jan 05 J.Young: dyn alloc - establish both horizontal & vertical
C                      domain specifications in one module (GRID_CONF)
C   16 Sep 16 J.Young: update for inline procan (IPR)
C-----------------------------------------------------------------------
```

Sources: [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L1-L55), [driver.F](CCTM/src/driver/driver.F#L1-L65)

### Inline Documentation Standards

- **Variable definitions** with units in declaration comments
- **Algorithm references** embedded inline with relevant code segments
- **Unit conversion documentation** at module boundaries
- **Environment variable descriptions** when reading runtime configuration

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L220-L235), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L115-L130)

## Build System and Compilation

CMAQ uses **Bldmake**, a custom build system that reads ASCII configuration files to determine the complete set of source files, modules, and compiler flags required for each executable. This configuration-driven approach enables flexible mechanism selection and optional feature compilation.

Sources: [bldmake.f](UTIL/bldmake/src/bldmake.f#L1-L80), [config_cmaq.csh](config_cmaq.csh#L1-L150)

### Configuration File Structure

The build system processes `.cfg` files that specify:

- Source file lists by module directory
- Fortran module dependencies
- Conditional compilation flags (`#ifdef` directives)
- Compiler-specific library paths

Sources: [bldmake.f](UTIL/bldmake/src/bldmake.f#L35-L80)

### Compiler Configuration

The `config_cmaq.csh` script centralizes compiler settings for Intel, PGI, and GFortran:

| Compiler | Fortran Command | Optimization Flags | Debug Flags |
|----------|-----------------|-------------------|-------------|
| **Intel** | `mpiifort` | `-O3 -fno-alias -mp1 -fp-model source` | `-O0 -g -check bounds -traceback` |
| **PGI** | `mpifort` | `-O3 -Mextend -mcmodel=medium` | `-O0 -g -Mbounds -traceback` |
| **GFortran** | `mpif90` | `-O3 -ffixed-form -funroll-loops` | `-O0 -g -fcheck=all -fbacktrace` |

Sources: [config_cmaq.csh](config_cmaq.csh#L55-L150), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L120-L145)

### Conditional Compilation

CMAQ uses preprocessor directives to enable optional features:

| Flag | Feature |
|------|---------|
| `parallel` | MPI parallel processing |
| `isam` | Integrated Source Apportionment Method |
| `sens` | Decoupled Direct Method (DDM-3D) |
| `mpas` | MPAS-CMAQ coupled model |
| `twoway` | WRF-CMAQ two-way coupling |

Sources: [driver.F](CCTM/src/driver/driver.F#L95-L130), [sciproc.F](CCTM/src/driver/sciproc.F#L55-L75)

## Testing and Benchmarking

All contributions must pass comprehensive testing before acceptance. The CMAQ development team requires evidence of correctness across multiple configurations.

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L90-L130)

### Required Test Categories

| Test Type | Purpose | Requirements |
|-----------|---------|--------------|
| **Benchmark Test** | Baseline correctness | Southeast US 12km domain, July 1-14, 2016 |
| **Compiler Test** | Cross-compiler compatibility | Intel, GFortran, and PGI (if available) |
| **MPI Configuration Test** | Parallel correctness | Serial and multi-processor runs (≥16 PEs) |
| **Model Performance Test** | Result impact assessment | 1:1 scatter plots, difference statistics |

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L100-L145)

### Validation Tools

- **m3diff**: Quantifies min/max/mean differences between model runs
- **VERDI**: Creates absolute difference plots for spatial analysis
- **1:1 Scatter Plots**: Demonstrates point-by-point agreement between simulations

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L115-L125)

## Next Steps

For developers preparing to contribute code to CMAQ, the following pages provide complementary guidance:

- **[Version Control and Contribution Workflow](31-version-control-and-contribution-workflow)** — Detailed git workflow, branching strategy, and pull request procedures
- **[Parallel Implementation and Performance Optimization](33-parallel-implementation-and-performance-optimization)** — MPI patterns, domain decomposition, and performance tuning
- **[Chemical Mechanism Compilation Workflow](12-chemical-mechanism-compilation-workflow)** — Bldmake configuration for custom mechanisms