The CMAQ modeling system ships with a suite of postprocessing utilities and Python-based tools designed to transform raw model output into evaluation-ready formats, pair modeled concentrations with observational datasets, and generate spatial inputs for emission control and source apportionment. This page documents the architecture, capabilities, and integration patterns of these tools, enabling intermediate developers to construct efficient evaluation workflows.

The postprocessing pipeline follows a clear data-flow sequence: raw I/O API outputs from the CCTM are first **aggregated and transformed** (via `combine` or `hr2day`), then **paired with observations** (via `sitecmp` or `sitecmp_dailyo3`), and optionally **extracted at point locations** (via `writesite` or `calc_tmetric`). Python tools in `PYTOOLS` complement this pipeline by handling geometric preprocessing (shapefile-to-grid mapping) and ocean-data augmentation (DMS and chlorophyll-a).

## Architecture Overview

The CMAQ postprocessing ecosystem comprises six Fortran programs and three Python utilities, all operating on I/O API or netCDF data formats. The tools share a common module library for file I/O, grid handling, time-step management, and species definition parsing.

```mermaid
graph TD
    subgraph "CCTM Raw Output"
        ACONC["ACONC (avg concentrations)"]
        CONC["CONC (instantaneous)"]
        DEP["DEP (deposition)"]
        ELMO["ELMO (lumped species)"]
    end

    subgraph "Fortran POST Tools"
        combine["combine<br/>Species aggregation &<br/>unit transformation"]
        hr2day["hr2day<br/>Hourly → daily metrics<br/>8hr max, SUM06, W126"]
        calc_tmetric["calc_tmetric<br/>Time-averaging &<br/>summation"]
        sitecmp["sitecmp<br/>Model-observation<br/>pairing (multi-species)"]
        sitecmp_o3["sitecmp_dailyo3<br/>Daily ozone metrics<br/>comparison"]
        writesite["writesite<br/>Point extraction<br/>to CSV"]
    end

    subgraph "Python PYTOOLS"
        shp2cmaq["shp2cmaq<br/>Shapefile → grid mask"]
        dmschlo["dmschlo<br/>DMS & Chlorophyll-A<br/>ocean data"]
    end

    ACONC --> combine
    CONC --> combine
    DEP --> combine
    ELMO --> combine

    combine --> sitecmp
    combine --> sitecmp_o3
    combine --> hr2day
    combine --> writesite
    combine --> calc_tmetric

    CONC --> hr2day
    ACONC --> hr2day

    hr2day --> sitecmp

    shp2cmaq -. "grid masks for DESID/ISAM" .-> ACONC
    dmschlo -. "OCEAN file augmentation" .-> CONC
```

The shared module architecture across Fortran tools reduces duplication and ensures consistent behavior. Tools like `combine`, `hr2day`, and `sitecmp` reuse modules for grid coordinate transforms, I/O API file access, time-zone handling, and expression evaluation.

Sources: [POST/README.md](POST/README.md#L1-L24), [POST/combine/src/module_specdef.F](POST/combine/src/module_specdef.F#L1-L80), [POST/combine/src/module_evaluator.F](POST/combine/src/module_evaluator.F#L1-L100), [POST/sitecmp/src/sitecmp.F](POST/sitecmp/src/sitecmp.F#L1-L100)

## Fortran POST Tools

### combine — Species Aggregation and Transformation

The `combine` utility is the cornerstone of the postprocessing pipeline. It reads variables from multiple I/O API or `wrfout` input files, evaluates user-defined mathematical expressions, and writes derived variables to a new I/O API output file. The tool's flexibility stems from its **species definition file** mechanism, which decouples expression logic from compiled code.

**Expression syntax** follows a comma-separated record format:

```
variable_name, units, formula_expression
```

Formulas reference input variables using the notation `VARNAME[file_number]`, where `file_number` corresponds to the input file position (e.g., `O3[1]` references O3 from INFILE1). Mathematical operators (`^`, `+`, `-`, `*`, `/`) follow standard precedence, and parentheses enforce evaluation order. The evaluator module supports over 20 grid-cell functions (LOG, EXP, SIN, SQRT, etc.) and four cross-file aggregation functions (FMAX, FMIN, FAVG, FSDEV).

**Typical workflow**:

```bash
setenv SPECIES_DEF "SpecDef_cb6r5_ae7_aq.txt"
setenv INFILE1  "CCTM_ACONC_v55_2023_07_01.nc"
setenv INFILE2  "CCTM_ELMO_v55_2023_07_01.nc"
setenv OUTFILE  "COMBINE_ACONC_v55_2023_07_01.nc"
```

The distributed `scripts/spec_def_files/` directory contains mechanism-specific definition files (e.g., `SpecDef_cb6r5_ae7_aq.txt`, `SpecDef_cracmm1_ae7_aq.txt`) that define expressions for NOx, PM2.5, sulfate, and other observationally relevant species. Separate deposition-focused definition files (`SpecDef_Dep_*.txt`) aggregate dry and wet deposition fluxes.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `GENSPEC` | Generate a new SPECIES_DEF file from INFILE1 | N |
| `SPECIES_DEF` | Path to species definition file | Required |
| `INFILE1`–`INFILE63` | Input I/O API or wrfout files | Required |
| `OUTFILE` | Output I/O API file name | Required |
| `IOAPI_ISPH` | Projection sphere type | 20 (WRF/CMAQ match) |

**Key architectural detail**: The `module_evaluator.F` component implements a recursive-descent expression parser that handles nested parentheses, conditional ternary operators (`condition ? true_val : false_val`), and cross-file aggregation functions. The parser processes expressions at each time step, populating a buffer array that is then written to the output file.

Sources: [POST/combine/README.md](POST/combine/README.md#L1-L119), [POST/combine/src/combine.F](POST/combine/src/combine.F#L1-L100), [POST/combine/src/module_evaluator.F](POST/combine/src/module_evaluator.F#L1-L100)

### hr2day — Hourly to Daily Metric Computation

The `hr2day` utility transforms gridded hourly I/O API files into daily-value files. Unlike `combine`, which operates on per-time-step expressions, `hr2day` aggregates across the full 24-hour (or configurable) window for each grid cell, producing daily summary metrics.

**Supported daily operations**:

| Operation | Description | Use Case |
|-----------|-------------|----------|
| `SUM` | Sum of 24 hourly values | Daily deposition totals |
| `AVG` | Arithmetic mean of 24 values | Daily average concentrations |
| `MIN` / `MAX` | Minimum / maximum hourly value | Peak concentration tracking |
| `HR@MIN` / `HR@MAX` | Hour at which min/max occurs | Diurnal pattern analysis |
| `8HRMAX` | Maximum rolling 8-hour average | NAAQS ozone compliance |
| `SUM06` | Sum of ozone values > 60 ppb | Secondary ozone standard |
| `W126` | Weighted ozone index (8am–7pm) | Vegetation exposure assessment |
| `@8HRMAXO3` | Average within 8hr-max period | Ozone exposure metrics |
| `TZ` | Time zone offset | Grid-cell time zone mapping |

Species definitions use environment variables `SPECIES_1` through `SPECIES_n`, each following the format:

```bash
setenv SPECIES_1 "O3,ppbV,1000*O3,8HRMAX"
```

This computes the daily maximum 8-hour average of `1000*O3` (converting ppmV to ppbV) and writes it as `O3` with units `ppbV`.

**Time zone handling** is a critical feature. The `TZFILE` parameter points to a CSV file (`tz.csv` or `tz_legacy.csv`) that defines polygon boundaries for each time zone. When `USELOCAL=Y`, `hr2day` shifts daily windows to local standard time, which is essential for regulatory metrics like the 8-hour ozone standard. The `HOURS_8HRMAX` parameter controls whether 24 or 17 rolling 8-hour windows are evaluated (7am–11pm vs. midnight–midnight local time).

| Parameter | Description | Default |
|-----------|-------------|---------|
| `USELOCAL` | Use local time for daily windows | N |
| `USEDST` | Apply daylight saving time | N |
| `TZFILE` | Time zone boundary file | Required if USELOCAL=Y |
| `PARTIAL_DAY` | Allow partial days (< 18 hours) | N |
| `HOURS_8HRMAX` | Number of 8hr windows (24 or 17) | 24 |
| `M3_FILE_1`–`M3_FILE_63` | Input hourly I/O API files | Required |
| `OUTFILE` | Output daily I/O API file | Required |

Sources: [POST/hr2day/README.md](POST/hr2day/README.md#L1-L128), [POST/hr2day/src/module_evaluator.F](POST/hr2day/src/module_evaluator.F#L1-L80)

### sitecmp — Model-Observation Pairing

The `sitecmp` utility generates CSV files that pair modeled concentrations with observational data from multiple monitoring networks. It is the primary tool for quantitative model evaluation, supporting hourly, daily, and weekly observation datasets.

**Supported observation networks**:

| TABLE_TYPE | Network | Temporal Resolution | Time Period |
|------------|---------|---------------------|-------------|
| `IMPROVE` | Interagency Monitoring of Protected Visual Environments | Daily | Midnight–midnight |
| `CASTNET` | Clean Air Status and Trends Network | Hourly / Weekly | Variable |
| `STN` / `CSN` | Chemical Speciation Network | Daily | 9am–8:59am |
| `NADP` | National Atmospheric Deposition Program | Weekly | 9am–8:59am |
| `MDN` | Mercury Deposition Network | Weekly | 9am–8:59am |
| `SEARCH` | Southeastern Aerosol Research and Characterization | Hourly / Daily | Variable |
| `AIRMON` | Air Quality System Special Monitors | Variable | Variable |

**Spatial matching**: `sitecmp` extracts model values from the grid cell containing each monitor location (defined by latitude/longitude in `SITE_FILE`). **Temporal matching** varies by network type — hourly observations are matched one-to-one, daily observations trigger averaging of 24 hourly model values, and weekly observations trigger averaging or summing over the specified interval. All temporal matching accounts for the monitor's time zone offset.

**Species definition format** uses typed environment variables (`AERO_n`, `GAS_n`, `WETCON_n`, `WETDEP_n`, `PREC_n`, `CHAR_n`), each defining observed and modeled expressions:

```bash
setenv AERO_1 "SO4f_val,ug/m3,ASO4T,,sulfate"
setenv GAS_1  "O3,ppbV,1000*O3,ppbV,ozone"
```

This structure allows asymmetric definitions where observed and modeled species have different names, units, and transformation formulas.

| Parameter | Description | Required |
|-----------|-------------|----------|
| `TABLE_TYPE` | Observation network type | Yes |
| `M3_FILE_#` | Modeled species I/O API files | Yes |
| `SITE_FILE` | Monitor locations (CSV with stat_id, lat, lon) | Yes |
| `IN_TABLE` | Observed data file | Yes |
| `OUT_TABLE` | Output paired data CSV | Yes |
| `PRECIP` | Precipitation field name | No (default "Precip") |
| `APPLY_DLS` | Apply daylight saving time | No (default N) |
| `TIME_SHIFT` | Hour offset for model files | No (default 0) |

Sources: [POST/sitecmp/README.md](POST/sitecmp/README.md#L1-L179), [POST/sitecmp/src/sitecmp.F](POST/sitecmp/src/sitecmp.F#L1-L100), [DOCS/Users_Guide/CMAQ_UG_ch08_analysis_tools.md](DOCS/Users_Guide/CMAQ_UG_ch08_analysis_tools.md#L34-L63)

### sitecmp_dailyo3 — Daily Ozone Metrics Comparison

The `sitecmp_dailyo3` utility specializes in ozone evaluation, computing daily metrics from hourly modeled and observed ozone concentrations and outputting paired results for regulatory assessment.

**Output metrics** include:

- Daily maximum 1-hour ozone concentration
- Daily maximum 8-hour ozone concentration (MDA8)
- Starting hour of the 8-hour maximum period
- Number of hours exceeding the ozone threshold

The tool extracts model values from the grid cell containing each monitor **and** from the 9-cell neighborhood centered on the monitor, enabling both point-to-point and spatial maximum comparisons. This dual extraction is particularly useful for evaluating model performance in capturing peak ozone events, which may occur in adjacent grid cells.

**QA flag handling** supports CASTNET data quality flags via `QA_FLAG_CHECK`, `QA_FLAG_HEADER`, and `QA_FLAG_VALUES` parameters, allowing users to filter out flagged observations during comparison.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `OBS_SPECIES` | Ozone column name in observation file | "O3" |
| `OZONE` | Model ozone expression and units | "1000*O3,ppbV" |
| `OBS_FACTOR` | Observation unit conversion factor | 1 |
| `HOURS_8HRMAX` | 8hr window count (24 or 17) | 24 |
| `PARTIAL_DAY` | Partial day hour range | Full day |
| `QA_FLAG_CHECK` | Use QA flags from observation file | N |
| `LAMBXY` | Include projection coordinates in output | N |

Sources: [POST/sitecmp_dailyo3/README.md](POST/sitecmp_dailyo3/README.md#L1-L108)

### calc_tmetric — Temporal Averaging and Summation

The `calc_tmetric` utility computes temporally averaged or summed values across multiple time steps from one or more gridded I/O API files. It is simpler than `combine` (no expression evaluation) but optimized for straightforward time aggregation.

```bash
setenv OPERATION AVG
setenv SPECIES_1 O3
setenv SPECIES_2 NO2
setenv M3_FILE_1 "CCTM_ACONC_v55_2023_07.nc"
setenv OUTFILE "O3_AVG_JULY.nc"
```

Setting `SPECIES_1=ALL` processes every variable in the input file. The tool concatenates time steps from all input files, eliminates duplicates, and then computes the specified operation (SUM or AVG) across the resulting time series.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `OPERATION` | SUM or AVG | SUM |
| `SPECIES_#` | Species to process (or ALL) | Required |
| `M3_FILE_#` | Input I/O API files | Required |
| `OUTFILE` | Output I/O API file | Required |

Sources: [POST/calc_tmetric/README.md](POST/calc_tmetric/README.md#L1-L39)

### writesite — Point Location Data Extraction

The `writesite` utility extracts species values at defined site locations from an I/O API file and writes them to a CSV file. It is the inverse operation of `sitecmp`: instead of pairing model output with observations, it simply samples the model grid at specified coordinates.

**Site file format** uses three fields per line: `LABEL`, `X`, `Y`, where X/Y are longitude/latitude by default (or column/row indices when `USECOLROW=Y`). The `TZFILE` parameter enables local time conversion for hourly data extraction.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `INFILE` | Input I/O API file | Required |
| `SITE_FILE` | Site locations (label, x, y) | Optional (processes all cells if omitted) |
| `OUTFILE` | Output CSV file | Required |
| `LAYER` | Vertical layer to extract | 1 |
| `USELOCAL` | Convert to local standard time | N |
| `SPECIES_#` | Species to extract (or ALL) | Required |
| `PRTHEAD` | Output header records | Y |

Sources: [POST/writesite/README.md](POST/writesite/README.md#L1-L69)

## Python PYTOOLS

The `PYTOOLS` directory provides Python-based utilities for geometric preprocessing and ocean data augmentation. These tools require Python 3.6+ and are distributed as Jupyter notebooks or standalone scripts.

### shp2cmaq — Shapefile to CMAQ Grid Mask

The `shp2cmaq` tool converts geographic shapefiles into I/O API-format grid mask files compatible with CMAQ's DESID (emission control) and ISAM (source apportionment) modules. It uses `geopandas` and `cmaqsatproc` to compute fractional area overlap between each polygon and grid cell.

**Output variables** for each unique attribute value:

- `{ATTR}_{value}`: Fractional coverage [0–1] of the attribute value in each cell
- `{ATTR}_DOM`: Numeric code of the dominant (largest fractional coverage) attribute value
- `{ATTR}_TOT`: Total fractional coverage of any attribute value

The tool also supports **overlap-weighted variables**, where a numeric attribute (e.g., population) is distributed to grid cells proportionally to area overlap. This enables population-weighted emission allocation.

```bash
# Command-line usage
python shp2cmaq.py cb_2022_us_state_500k.zip STUSPS 12US1

# Python API usage
from shp2cmaq import shp2cmaq
shp2cmaq('cb_2022_us_state_500k.zip', 'STUSPS', '12US1')
```

| Input | Description |
|-------|-------------|
| Shapefile (`.shp` or `.zip`) | Geographic boundaries with attributes |
| `attrkey` | Attribute column name for classification |
| `GRIDDESC` domain name | Target CMAQ grid definition (e.g., `12US1`, `36US3`) |
| `srckey` (optional) | Numeric attribute for weighted output |

Sources: [PYTOOLS/shp2cmaq/README.md](PYTOOLS/shp2cmaq/README.md#L1-L178)

### dmschlo — Ocean Data for DMS and Halogen Chemistry

The `dmschlo` tool augments CMAQ OCEAN files with dimethyl sulfide (DMS) and chlorophyll-a (CHLO) concentrations required by the `cb6r5m` chemical mechanism. It processes monthly climatologies from NASA MODIS-Aqua (chlorophyll) and the SOLAS project (DMS) and interpolates them onto the CMAQ grid.

**Processing workflow** (executed via Jupyter notebooks):

1. Load an existing OCEAN file with OPEN and SURF variables
2. Download monthly DMS and chlorophyll source data
3. Remap source data to CMAQ grid using area-overlap fraction
4. Output monthly OCEAN files with DMS and CHLO variables

The tool requires CDO v1.9.6+ for polar stereographic domain remapping (second-order flux-conserving interpolation). A visualization notebook (`CMAQ_DMS_ChlorA_Plot.ipynb`) is provided for quality assurance of the output fields.

Sources: [PYTOOLS/dmschlo/README.md](PYTOOLS/dmschlo/README.md#L1-L94)

## Integration Workflow

A complete postprocessing and evaluation workflow typically follows this sequence:

```mermaid
flowchart LR
    A[CCTM Output<br/>ACONC, CONC, ELMO, DEP] --> B[combine<br/>Species aggregation]
    B --> C{Evaluation Path}
    C -->|Hourly pairing| D[sitecmp<br/>Multi-species CSV]
    C -->|Ozone metrics| E[hr2day<br/>Daily metrics]
    E --> F[sitecmp_dailyo3<br/>Ozone CSV]
    C -->|Time averages| G[calc_tmetric<br/>Averaged fields]
    C -->|Point extraction| H[writesite<br/>Site CSV]
    
    D --> I[AMET / Python<br/>Statistical analysis]
    F --> I
    G --> J[VERDI / NCL<br/>Visualization]
    H --> I
```

**Key workflow patterns**:

1. **Regulatory evaluation**: `combine` → `hr2day` → `sitecmp_dailyo3` produces MDA8 ozone comparisons for NAAQS compliance assessment.
2. **Aerosol evaluation**: `combine` (with ELMO aggregation) → `sitecmp` (with IMPROVE/CSN observation files) produces PM2.5 speciation comparisons.
3. **Deposition evaluation**: `combine` (with `SpecDef_Dep_*.txt`) → `sitecmp` (with NADP/MDN observation files) produces wet/dry deposition comparisons.
4. **Custom grid inputs**: `shp2cmaq` produces grid mask files used by DESID for regional emission scaling and by ISAM for geographic source tagging.

Observation datasets compatible with `sitecmp` and `sitecmp_dailyo3` are available from the CMAS Data Warehouse Google Drive for years 2000–2020, covering AQS, CASTNET, IMPROVE, CSN, NADP, SEARCH, and other networks. The Atmospheric Model Evaluation Tool (AMET) provides an automated pipeline that wraps these utilities and generates standardized evaluation plots.

Sources: [DOCS/Users_Guide/CMAQ_UG_ch08_analysis_tools.md](DOCS/Users_Guide/CMAQ_UG_ch08_analysis_tools.md#L1-L117), [POST/README.md](POST/README.md#L1-L24), [PYTOOLS/README.md](PYTOOLS/README.md#L1-L23)

## Next Steps

- For detailed model output variable definitions, see [Model Outputs](7-model-outputs)
- For process-level diagnostics within the CCTM, see [Process Analysis (IPR, IRR, Budget Tool)](25-process-analysis-ipr-irr-budget-tool)
- For emission control region definition using `shp2cmaq` output, see [Emission Control and Scaling (DESID)](30-emission-control-and-scaling-desid)
- For source apportionment using geographic regions, see [Integrated Source Apportionment Method (ISAM)](22-integrated-source-apportionment-method-isam)