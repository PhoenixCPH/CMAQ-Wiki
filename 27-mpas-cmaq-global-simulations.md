The MPAS-CMAQ coupled system represents CMAQ's extension from regional to global-scale air quality modeling. By integrating the Community Multiscale Air Quality (CMAQ) chemistry-transport model with the Model for Prediction Across Scales (MPAS) atmosphere developed by NCAR, this system enables seamless multiscale simulations—from global coverage down to locally refined regions—using a single unified grid.

**Current scope**: MPAS-CMAQ was introduced in CMAQv5.5 and operates exclusively in pre-configured coupled mode, where CMAQ chemistry is embedded within the MPAS atmosphere executable. Standalone CMAQ operation driven by archived MPAS meteorology is planned for a future release.

Sources: [CMAQ_UG_ch14_MPAS-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch14_MPAS-CMAQ.md#L1-L12), [CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md#L1-L15)

## System Architecture

The MPAS-CMAQ architecture fundamentally differs from the [WRF-CMAQ Two-Way Coupling](26-wrf-cmaq-two-way-coupling) approach. Rather than two separate executables exchanging data at configurable frequencies, MPAS-CMAQ compiles CMAQ as a physics package embedded directly within the MPAS atmosphere model. This unified executable design eliminates the interpolation step between meteorological and chemical grids, since both models operate on the same MPAS Voronoi mesh.

```mermaid
graph TB
    subgraph "MPAS-CMAQ Unified Executable (atmosphere_model)"
        subgraph "MPAS Atmosphere Core"
            DY[Dynamical Core]
            PH[Physics Parameterizations<br>WRF Physics Tables]
            IO[MPAS I/O via PIO]
        end
        subgraph "CMAQ Chemistry Package"
            CC[CCTM Chemistry Solver]
            CP[Coupling Module<br>gencoor_local_cons]
            EM[Inline Emissions<br>BEIS/MEGAN/Gridded]
            DD[Dry Deposition M3DRY/STAGE]
        end
        DY -->|State variables| PH
        PH -->|Meteorological fields| CC
        CC -->|Aerosol optical props| PH
        CP -->|Jacobian/Density transforms| CC
    end

    subgraph "External I/O"
        MIN[MPAS Inputs<br>init/ mesh/ static]
        CIN[CMAQ Inputs<br>ICON/BCON/Emissions]
        MOUT[MPAS Outputs<br>history/diag/restart]
        COUT[CMAQ Outputs<br>CCTM_OUT/CCTM_EMIS_DIAG]
    end

    MIN --> DY
    CIN --> CC
    PH --> MOUT
    CC --> COUT
```

The coupling module `couple.F` in `gencoor_local_cons` performs coordinate-conservative transformations between mixing ratios and mass-based concentrations using the metric tensor Jacobian (`JACOBM`) and air-density-weighted Jacobian (`DENSA_J`). This ensures mass conservation on the unstructured MPAS mesh during transport steps.

Sources: [couple.F](CCTM/src/couple/gencoor_local_cons/couple.F#L1-L60), [couple.F](CCTM/src/couple/gencoor_local_cons/couple.F#L110-L160), [CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md#L8-L12)

## Coupling Module: Coordinate Transformation

The heart of MPAS-CMAQ integration lies in the `COUPLE` and `DECOUPLE` entry points within [`couple.F`](CCTM/src/couple/gencoor_local_cons/couple.F#L30-L35). These routines handle bidirectional unit conversions required when transitioning between chemistry (which operates in concentration space) and transport (which operates in mass-conservative space on the Voronoi mesh).

| Transformation | Entry Point | Mathematical Operation | Species Types |
|---------------|-------------|----------------------|---------------|
| Chemistry → Transport | `COUPLE` | C × RHOJ (gas/NR/tracer)<br>C × JACOBM / CONV (aerosol mass)<br>C × JACOBM (aerosol number/surface) | Gas-phase, non-reactive, tracers, aerosols |
| Transport → Chemistry | `DECOUPLE` | C / RHOJ (gas/NR/tracer)<br>CONV × C / JACOBM (aerosol mass)<br>C / JACOBM (aerosol number/surface) | Gas-phase, non-reactive, tracers, aerosols |

The `RHOJ` field represents air density multiplied by the square root of the determinant of the metric tensor (the "total" Jacobian), while `JACOBM` represents the Jacobian alone. The conversion factor `CONV = 10⁹` bridges grams-per-kilogram and micrograms-per-gram units for aerosol species.

Aerosol species are classified by prefix: `NUM` (number density, #/m³), `SRF` (surface area, m²/m³), and all others (mass concentration, µg/m³). This classification determines which Jacobian field and conversion factor applies during the transform.

Sources: [couple.F](CCTM/src/couple/gencoor_local_cons/couple.F#L62-L75), [couple.F](CCTM/src/couple/gencoor_local_cons/couple.F#L130-L175), [couple.F](CCTM/src/couple/gencoor_local_cons/couple.F#L280-L310)

## Grid Representation Comparison

The transition from WRF-CMAQ to MPAS-CMAQ introduces a fundamentally different spatial discretization. Understanding this distinction is essential for developers adapting code between the two coupled systems.

| Aspect | WRF-CMAQ | MPAS-CMAQ |
|--------|----------|-----------|
| **Grid topology** | Structured Cartesian (lat-lon or Lambert conformal) | Unstructured Voronoi (spherical centroidal tessellation) |
| **Horizontal coordinate coupling** | `gencoor_wrf_cons/couplewrf.F` | `gencoor_local_cons/couple.F` |
| **Grid definition module** | Multi-module horizontal grid definitions | Single unified grid via MPAS mesh file |
| **Variable interpolation** | I/O API `INTERPX` for structured grids | `interpolate_var` via `CENTRALIZED_IO_MODULE` |
| **Parallel I/O** | I/O API + netCDF | PIO (Parallel I/O) library + netCDF |
| **Mesh refinement** | Nesting (one-way or two-way) | Variable-resolution via Spherical Centroidal Voronoi Tessellation (SCVT) |
| **Boundary conditions** | Lateral BCON required | Global domain; no lateral boundaries |

The `CENTRALIZED_IO_MODULE` referenced in the coupling code provides variable interpolation capabilities that replace the I/O API-dependent `INTERPX` calls used in the WRF-coupled variant.

Sources: [couple.F](CCTM/src/couple/gencoor_local_cons/couple.F#L38-L40), [couplewrf.F](CCTM/src/couple/gencoor_wrf_cons/couplewrf.F#L50-L55)

## Build System and Compilation

MPAS-CMAQ uses a two-stage build process that differs significantly from standalone CMAQ compilation. The CMAQ chemistry code is first built into a build directory, then copied into the MPAS source tree and compiled as part of the MPAS atmosphere executable.

```mermaid
flowchart LR
    A[Clone CMAQ MPAS_CMAQ branch] --> B[Run bldit_cctm.csh<br>with build_mpas_cmaq enabled]
    B --> C[Generate BLD_CCTM_* directory<br>with Makefile.mpas_cmaq]
    C --> D[Copy BLD directory to<br>MPAS/src/core_atmosphere/cmaq]
    D --> E[Clone MPAS USEPA/MPAS<br>branch MPAS7.0]
    E --> F[make gfortran CORE=atmosphere<br>USE_PIO2=true]
    F --> G[atmosphere_model executable]
    
    style A fill:#e1f5fe
    style G fill:#c8e6c9
```

Key build configuration points:

- The `bldit_cctm.csh` script must have `build_mpas_cmaq` enabled to generate `Makefile.mpas_cmaq`
- Standard `config_cmaq.csh` compiler settings are **not** used; the MPAS Makefile controls compilation flags
- PIO (Parallel I/O) library is required instead of I/O API for the coupled build
- The resulting executable is named `atmosphere_model`, located in the MPAS top-level directory
- WRF physics tables must be available at `MPAS/src/core_atmosphere/physics/physics_wrf/files`

Sources: [CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md#L70-L95), [CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md#L100-L130)

## Library Dependencies

MPAS-CMAQ requires an extended library stack beyond standard CMAQ. The following table summarizes the required libraries and their roles:

| Library | Purpose | Source |
|---------|---------|--------|
| **PIO** (ParallelIO) | Parallel I/O for MPAS mesh reading/writing | [NCAR/ParallelIO](https://github.com/NCAR/ParallelIO) |
| **PnetCDF** | Parallel netCDF for high-performance I/O | MPAS sources |
| **HDF5** | Hierarchical data format (netCDF backend) | MPAS sources |
| **netCDF-C** | C interface for netCDF operations | Standard distribution |
| **netCDF-Fortran** | Fortran interface for netCDF | Standard distribution |
| **MPI** | Message passing for distributed memory parallelism | OpenMPI or MVAPICH2 |
| **CURL** | HTTP/HTTPS data retrieval | Standard distribution |
| **Zlib** | Compression library | Standard distribution |

Library installation scripts are provided for specific compiler versions: `gcc-9.1`, `gcc-11.4.1`, `ifort-18.0.2`, and `ifort-2024`.

Sources: [CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md#L16-L40)

## Runtime Execution

MPAS-CMAQ execution is controlled through the MPAS `namelist.atmosphere` file and a run script (`run.csh`). The system produces both MPAS diagnostic output and CMAQ-specific output files.

### Output File Inventory

| File Pattern | Origin | Contents |
|-------------|--------|----------|
| `history.YYYY-MM-DD.nc` | MPAS | Meteorological fields, 3D state variables |
| `diag.YYYY-MM-DD.nc` | MPAS | Diagnostic output, 2D surface fields |
| `restart.YYYY-MM-DD_HH.MM.SS.nc` | MPAS | Model restart state for continuation |
| `CCTM_OUT_YYYYMMDD.nc` | CMAQ | Chemical species concentrations |
| `CCTM_EMIS_DIAG_YYYYMMDD.nc` | CMAQ | Emissions diagnostic output |
| `CCTM_SOILOUT_YYYYMMDD.nc` | CMAQ | Soil-related diagnostic output |
| `CCTM_BDSNPOUT_YYYYMMDD.nc` | CMAQ | Biogenic emissions diagnostic output |
| `CCTM_BUDGET_APPL.txt` | CMAQ | Mass budget summary |
| `CTM_LOG_*.txt` | CMAQ | Per-process CMAQ log files |

### System Requirements (120 km Uniform Grid Benchmark)

| Resource | Minimum Specification |
|----------|----------------------|
| Processors | 32 cores |
| Memory | 16 GB RAM |
| Storage | 400 GB hard drive |

Sources: [CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md#L400-L430), [CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md#L44-L55)

## Input Data Acquisition

MPAS-CMAQ benchmark input data is hosted on AWS S3 and includes both MPAS-specific inputs (mesh initialization, static fields) and CMAQ inputs (emissions, initial/boundary conditions).

```mermaid
graph LR
    S3[s3://mpas-cmaq/120_uniform] --> MP[mpas_inputs/]
    S3 --> CM[cmaq_inputs/]
    MP --> MI[init.nc / mesh files]
    MP --> MS[static.nc / land surface]
    CM --> CE[emissions/one_day/]
    CM --> CO[other / ICON BCON]
```

The 120 km uniform grid benchmark provides a globally consistent test case covering January 1-2, 2017. Variable-resolution benchmarks with regional refinement are also available for production-scale simulations.

Sources: [CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md#L300-L320)

## Key References

The MPAS-CMAQ system is documented in the following peer-reviewed publications:

- **Wong et al. (2024)**: Development of the MPAS-CMAQ Coupled System (V1.0) for Multiscale Global Air Quality Modeling. Geosci. Model Dev. Discussions.
- **Gilliam et al. (2021)**: Establishing the suitability of the model for prediction across scales for global retrospective air quality modeling. JGR Atmospheres, 126, e2020JD033588.
- **Bullock et al. (2018)**: Adding four-dimensional data assimilation by analysis nudging to MPAS-Atmosphere (v4.0). Geosci. Model Dev., 11, 2897-2922.

Sources: [CMAQ_UG_ch14_MPAS-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch14_MPAS-CMAQ.md#L16-L28), [CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md#L17-L20)

## Development and Code Repositories

MPAS-CMAQ development spans two repositories:

| Repository | Branch | Contents |
|-----------|--------|----------|
| [USEPA/CMAQ](https://github.com/USEPA/CMAQ) | `MPAS_CMAQ` | CMAQ chemistry code with `mio` and `mpas_cmaq` directories |
| [USEPA/MPAS](https://github.com/USEPA/MPAS) | `MPAS7.0` | MPAS atmosphere model with CMAQ integration hooks |

The `mio` directory in the CMAQ repository contains a prototype I/O system that removes the dependency on I/O API, while the `mpas_cmaq` directory contains the coupling code specific to MPAS integration.

Sources: [CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-MPAS-CMAQ-Coupled-Model.md#L8-L12), [CMAQ_UG_ch14_MPAS-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch14_MPAS-CMAQ.md#L13-L15)

## Next Steps

For hands-on experience with MPAS-CMAQ, follow the benchmark tutorial for your compiler:

- **GCC**: [MPAS-CMAQ Benchmark Tutorial (GCC)](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_gcc.md)
- **Intel**: [MPAS-CMAQ Benchmark Tutorial (Intel)](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_MPAS-CMAQ_Benchmark_intel.md)

For comparison with the regional coupled system, see [WRF-CMAQ Two-Way Coupling](26-wrf-cmaq-two-way-coupling). For understanding the underlying chemistry mechanisms used in MPAS-CMAQ simulations, refer to [CRACMM (Community Regional Atmospheric Chemistry Multiphase Mechanism)](19-cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism) and [CB6, RACM, and SAPRC Mechanisms](20-cb6-racm-and-saprc-mechanisms).