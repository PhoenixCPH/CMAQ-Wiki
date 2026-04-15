This document provides a comprehensive guide to CMAQ's input data architecture, file specifications, and benchmark test cases. Understanding the input data ecosystem is critical for successfully configuring simulations, troubleshooting execution failures, and extending the modeling system to new domains. The content bridges foundational knowledge from [Hardware and Software Prerequisites](3-hardware-and-software-prerequisites) with operational execution covered in [Execution Scripts and Runtime Parameters](8-execution-scripts-and-runtime-parameters).

## Input Data Architecture Overview

CMAQ employs a modular input data architecture where all files conform to the I/O API netCDF format. The modeling system requires meteorological fields, chemical initial and boundary conditions, emissions inventories, and land surface data—all spatially aligned to a common grid definition.

```mermaid
graph TB
    subgraph External_Data_Sources["External Data Sources"]
        WRF[WRF Meteorological Output]
        SMOKE[SMOKE Emissions Processor]
        GCM[Global Chemistry Models]
        EPIC[EPIC Agricultural Model]
        MEGAN[MEGAN Preprocessor]
    end

    subgraph Preprocessors["CMAQ Preprocessors"]
        MCIP[MCIP<br/>Meteorology-Chemistry<br/>Interface Processor]
        ICON[ICON<br/>Initial Conditions<br/>Processor]
        BCON[BCON<br/>Boundary Conditions<br/>Processor]
        OMI[create_omi<br/>Ozone Column Data]
    end

    subgraph Static_Config["Static Configuration Files"]
        GRIDDESC[GRIDDESC<br/>Grid Definition]
        NML[Species Namelist Files<br/>gc/ae/nr/tr_matrix.nml]
        CTRL[MISC_CTRL_NML<br/>DESID_CTRL_NML<br/>STAGECTRL_NML]
    end

    subgraph CCTM["CCTM Chemistry Transport Model"]
        INPUTS[(CMAQ Runtime Inputs)]
    end

    WRF --> MCIP
    SMOKE --> INPUTS
    GCM -.-> BCON
    EPIC --> INPUTS
    MEGAN --> INPUTS

    MCIP --> GRIDDESC
    MCIP --> INPUTS
    ICON --> INPUTS
    BCON --> INPUTS
    OMI --> INPUTS

    GRIDDESC --> ICON
    GRIDDESC --> BCON
    GRIDDESC --> CCTM
    NML --> CCTM
    CTRL --> CCTM

    INPUTS --> CCTM

    classDef external fill:#e8f4f8,stroke:#2980b9
    classDef preprocess fill:#f9e79f,stroke:#f39c12
    classDef static fill:#fadbd8,stroke:#e74c3c
    classDef cctm fill:#d5f5e3,stroke:#27ae60

    class WRF,SMOKE,GCM,EPIC,MEGAN external
    class MCIP,ICON,BCON,OMI preprocess
    class GRIDDESC,NML,CTRL static
    class CCTM,INPUTS cctm
```

The preprocessing pipeline transforms external data sources into CMAQ-compatible formats. MCIP processes WRF output into standardized meteorological fields, ICON generates initial chemical concentrations, and BCON creates lateral boundary conditions. These preprocessors, located in [`PREP/`](PREP/), share the GRIDDESC file format to ensure spatial consistency across all input datasets.

Sources: [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L1-L50), [run_cctm_Bench_2018_12NE3_CRACMM2.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh#L301-L330)

## Core Input File Categories

CMAQ input files fall into six functional categories, each serving distinct roles in the simulation workflow. All files use the I/O API logical naming convention, allowing runtime configuration through environment variables rather than hardcoded paths.

| Category | Environment Variable | File Type | Temporal Resolution | Spatial Dimensions | Source Processor |
|----------|---------------------|-----------|-------------------|-------------------|------------------|
| **Grid Definition** | `GRIDDESC` | ASCII | Static | N/A | MCIP or manual |
| **Initial Conditions** | `INIT_CONC_1` | GRDDED3 | Time-invariant | XYZ | ICON or previous CCTM output |
| **Boundary Conditions** | `BNDY_CONC_1` | BNDARY3 | Hourly | PERIM×Z | BCON or previous CCTM output |
| **Meteorology** | `MET_CRO_2D`, `MET_CRO_3D`, etc. | GRDDED3 | Hourly | XY, XYZ | MCIP |
| **Emissions** | `GR_EMIS_XXX`, `STK_EMIS_XXX` | GRDDED3 | Hourly | XY, XYZ | SMOKE |
| **Land Surface** | `OCEAN_1`, `LUFRAC_CRO`, `E2C_*` | GRDDED3 | Time-invariant/Daily | XY, XYL | Spatial Allocator, EPIC |

The meteorological category contains the most files, with separate datasets for cell centers (CRO), domain boundaries (BDY), and corner points (DOT). The naming convention distinguishes between 2D surface fields and 3D vertical profiles, enabling CMAQ to access the appropriate dimensional subset for each physical process.

Sources: [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L80-L140), [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L200-L280)

## Meteorological Input Specifications

MCIP produces the meteorological inputs that drive CMAQ's transport, diffusion, and deposition calculations. The output includes both time-invariant grid geometry and time-varying atmospheric state variables.

| Variable | Description | Units | Dimensions | Required |
|----------|-------------|-------|------------|----------|
| `LAT` / `LON` | Latitude / Longitude | degrees | XY | Yes |
| `HT` | Terrain elevation | m | XY | Yes |
| `DLUSE` | Dominant land use | category | XY | Yes |
| `LWMASK` | Land-water mask | 1=land, 0=water | XY | Yes |
| `PRSFC` | Surface pressure | Pa | XYT | Yes |
| `PBL` | Planetary boundary layer height | m | XYT | Yes |
| `TEMP2` | 2-m temperature | K | XYT | Yes |
| `WSPD10` | 10-m wind speed | m s⁻¹ | XYT | Yes |
| `LUFRAC` | Land use fraction by category | unitless | XYL | Yes |

The `IOFORM` configuration determines output format: `IOFORM=1` produces separate I/O API files for each variable group, while `IOFORM=2` consolidates all fields into `mcip.nc` and `mcip_bdy.nc` netCDF files. The current CMAQ release primarily supports `IOFORM=1`, with `IOFORM=2` marked as not fully compatible with the broader CMAQ system.

Sources: [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L280-L380)

## Species Namelist Files

The species namelist files define how each modeled pollutant interacts with initial conditions, boundary conditions, deposition, scavenging, and output modules. Four namelist files correspond to different pollutant classes: gas-phase (`gc_matrix.nml`), aerosol (`ae_matrix.nml`), non-reactive (`nr_matrix.nml`), and tracer (`tr_matrix.nml`).

Each namelist entry maps a CMAQ species to surrogate species for various physical processes. The mapping system enables flexible configuration without modifying source code. Key parameters include the IC/BC surrogate species and scaling factors, deposition velocity surrogates, wet scavenging mappings, and output switches for deposition and concentration files.

The namelist files are mechanism-specific and located in the build directory after compilation. For the CRACMM2 benchmark case, these files are generated in `BLD_CCTM_v55_gcc_cracmm2_stage/` and referenced via `NMLpath` in the run script.

Sources: [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L200-L260), [run_cctm_Bench_2018_12NE3_CRACMM2.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh#L100-L110)

## Benchmark Test Cases

CMAQ provides pre-configured benchmark datasets for installation verification and performance testing. These test cases cover multiple chemical mechanisms, deposition schemes, and instrumented model configurations.

| CMAQ Version | Mechanism | Domain | Period | Input Size | Output Variants | Data Access |
|-------------|-----------|--------|--------|------------|-----------------|-------------|
| v5.5 | CRACMM2 + STAGE | 12NE3 (12 km NE US) | July 1-2, 2018 | 6 GB | Base output | [AWS](https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/CMAQv5.5_2018_12NE3_Benchmark_cracmm2_stage_2Day_Input.tar.gz) |
| v5.5 | CB6r5 + M3DRY | 12NE3 | July 1-2, 2018 | — | Base output | [AWS](https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/output_CCTM_v55_gcc_Bench_2018_12NE3_cb6r5_ae7_aq_m3dry.tar.gz) |
| v5.5 | CB6r5 + STAGE | 12NE3 | July 1-2, 2018 | — | Base output | [AWS](https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/output_CCTM_v55_gcc_Bench_2018_12NE3_cb6r5_ae7_aq_stage.tar.gz) |
| v5.5-ISAM | CB6r5 + M3DRY | 12NE3 | July 1-2, 2018 | — | ISAM output | [AWS](https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/output_CCTM_v55_ISAM_gcc_Bench_2018_12NE3_cb6r5.tar.gz) |
| v5.5-DDM3D | CB6r5 + M3DRY | 12NE3 | July 1-2, 2018 | — | DDM-3D output | [AWS](https://cmaq-release-benchmark-data-for-easy-download.s3.amazonaws.com/v5_5/output_CCTM_v55_DDM3D_gcc_Bench_2018_12NE3_cb6r5.tar.gz) |
| v5.4/v5.5 | CB6r5 | 12US1 (12 km CONUS) | Full year 2018 | 6.1 TB | — | [AWS](https://cmas-cmaq-modeling-platform-2018.s3.amazonaws.com/index.html) |
| MPAS-CMAQ | — | Global (120 km) | Jan 1, 2017 | 215 GB | — | [AWS](https://mpas-cmaq.s3.amazonaws.com/index.html) |

The 12NE3 two-day benchmark serves as the primary installation verification case, featuring 344 columns × 279 rows × 35 vertical layers. The 12US1 annual dataset provides production-scale inputs for extended simulations, with netCDF-4/HDF5 compression reducing storage requirements.

Sources: [CMAQ_Data.md](DOCS/CMAQ_Data.md#L1-L45)

## Data Acquisition and Directory Organization

Benchmark data downloads follow a standardized directory structure that aligns with the `CMAQ_DATA` environment variable. The recommended organization separates input datasets from model output and reference results.

```
$CMAQ_DATA/
├── 2018_12NE3/                    # Benchmark input root
│   ├── icbc/                      # Initial/boundary conditions
│   │   ├── CCTM_ICON_v55_CRACMM2_STAGE_12NE3_20180701.nc
│   │   └── BCON_v55_CRACMM2_STAGE_2018_12NE3_20180701.nc
│   ├── emis/                      # Emissions inventories
│   │   ├── merged_nobeis_norwc/   # Gridded emissions
│   │   └── rwc/                   # Residential wood combustion
│   ├── met/mcipv5.4/              # MCIP-processed meteorology
│   │   ├── GRIDCRO2D_12NE3_*.nc
│   │   ├── METCRO2D_12NE3_*.nc
│   │   └── METCRO3D_12NE3_*.nc
│   ├── surface/                   # Land surface data
│   │   └── OCEAN_*_12NE3.nc
│   ├── epic/                      # EPIC agricultural data
│   └── GRIDDESC                   # Grid definition file
├── output_CCTM_v55_gcc_Bench_.../ # Simulation output
└── ref_output/                    # Reference output for comparison
```

The run script configures input paths through environment variables: `ICpath` and `BCpath` for initial/boundary conditions, `EMISpath` for gridded emissions, `METpath` for meteorology, and `SZpath` for surface/ocean data. This structure enables multiple simulation configurations to share common input datasets.

Sources: [run_cctm_Bench_2018_12NE3_CRACMM2.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh#L295-L310), [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L80-L100)

## Preprocessor Configuration

Each preprocessor in the `PREP/` directory serves a specific transformation function. MCIP requires WRF output files and a namelist configuration to generate meteorological inputs. ICON and BCON can derive conditions from either existing CCTM output files (for nested/windowed simulations) or from ASCII concentration profiles distributed with the repository.

The ASCII profile files represent annual average concentrations from a hemispheric CMAQ simulation over the Pacific Ocean for 2016. These profiles provide physically reasonable default conditions when observed or modeled boundary data are unavailable. For production simulations, users should replace these defaults with boundary conditions derived from regional or global chemistry models.

Sources: [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L50-L80), [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L450-L500)

## Emissions Input Configuration

CMAQ supports both gridded and inline point source emissions. Gridded emissions use the `GR_EMIS_XXX` naming convention with three-digit stream identifiers, while inline point sources use `STK_GRPS_XXX` for stack parameters and `STK_EMIS_XXX` for time-varying emission rates. The benchmark case configures two gridded emission streams (general anthropogenic and residential wood combustion) plus ten inline point source groups covering electric generating units, industrial sources, fires, and mobile sources.

The DESID control files (`DESID_CTRL_NML` and `DESID_CHEM_CTRL_NML`) manage the mapping between emission file species and chemical mechanism species. These files also control organic aerosol representation assumptions and must align with the emissions processing methodology used to generate the input files.

Sources: [run_cctm_Bench_2018_12NE3_CRACMM2.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh#L340-L400), [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L140-L180)

## Domain Windowing Capability

CMAQ supports spatial windowing, allowing input files covering a larger geographic area to be used for a smaller simulation domain. The windowing capability requires that the simulation domain be a proper subset of the input domain—meaning the input grid must fully contain the simulation grid with at least one cell of overlap on each boundary.

This capability is particularly useful when leveraging production-scale input datasets (such as the 12US1 annual files) for sub-regional studies without regenerating inputs. The windowing parameters are automatically extracted from the `GRIDDESC` file by matching the grid name specified via `GRID_NAME` environment variable.

Sources: [CMAQ_UG_ch04_model_inputs.md](DOCS/Users_Guide/CMAQ_UG_ch04_model_inputs.md#L180-L200)

## Verification and Troubleshooting

A successful benchmark run produces the message `>>---->  Program completed successfully  <----<<` in each processor's log file. Output includes up to 23 netCDF files spanning concentrations (`CGRID`, `ACONC`), deposition (`DRYDEP`, `WETDEP`), diagnostics (`PHOTDIAG`, `VDIFF`), and process analysis outputs.

Common input-related errors include incorrect file paths (logged as file-not-found errors), mismatched grid definitions between input files, and missing species in boundary condition files (which default to 1×10⁻³⁰). The `FL_ERR_STOP` environment variable controls whether inconsistent inputs cause abort (set to `Y`) or allow continuation with warnings (set to `N`).

Reference output data enables quantitative verification by comparing simulation results against known-good outputs generated on a standardized Linux environment (Red Hat Enterprise Linux 7.3, GCC 9.1.0, OpenMPI 4.0.1, I/O API 3.2). Minor numerical differences may occur due to domain decomposition variations across different processor counts.

Sources: [CMAQ_UG_tutorial_benchmark_cracmm2_stage.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_benchmark_cracmm2_stage.md#L200-L268), [run_cctm_Bench_2018_12NE3_CRACMM2.csh](CCTM/scripts/run_cctm_Bench_2018_12NE3_CRACMM2.csh#L220-L240)

## Next Steps

With input data acquired and organized, proceed to configure and execute simulations:

- **[Execution Scripts and Runtime Parameters](8-execution-scripts-and-runtime-parameters)** — Detailed coverage of run script configuration, MPI setup, and science options
- **[Preprocessor Pipeline (MCIP, ICON, BCON)](10-preprocessor-pipeline-mcip-icon-bcon)** — Deep dive into generating custom input data from WRF and other sources
- **[CMAQ Modeling System Overview](9-cmaq-modeling-system-overview)** — Architectural context for how inputs flow through the CCTM
- **[Running Your First Simulation](6-benchmark-tutorial-walkthrough)** — Step-by-step execution of the benchmark case

For domain-specific input preparation, consult the external tool documentation: [SMOKE](https://www.cmascenter.org/smoke/) for emissions processing, [MCIP](PREP/mcip/README.md) for meteorological preprocessing, and [Spatial Allocator](https://www.cmascenter.org/sa-tools/) for land surface data preparation.