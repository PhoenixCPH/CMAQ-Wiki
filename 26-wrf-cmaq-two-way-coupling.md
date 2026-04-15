The WRF-CMAQ two-way coupled model integrates the Weather Research and Forecasting (WRF) meteorological model with the Community Multiscale Air Quality (CMAQ) chemical transport model into a single executable, enabling bidirectional exchange of aerosol information that modifies the atmospheric energy budget during simulation. Unlike one-way coupling — where meteorological fields are precomputed and held static — the two-way system recalculates WRF dynamics at each coupling interval using aerosol optical properties derived from CMAQ's evolving concentration fields. This architecture is implemented entirely within the CMAQ source tree, with CMAQ functioning as a module called from WRF's time-stepping loop via a single source code principle.

Sources: [DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md#L1-L30), [CCTM/src/twoway/twoway_aqprep.F90](CCTM/src/twoway/twoway_aqprep.F90#L1-L80)

## Coupling Architecture

The two-way system replaces the traditional offline MCIP preprocessor with an inline meteorology preparation pipeline. WRF advances its atmospheric state, then invokes the `aqprep` subroutine which extracts WRF's native fields — temperature, pressure, humidity, cloud water, wind components, land-use categories — and transforms them into I/O API-conformant GRID and MET buffer files that CMAQ consumes as if they were MCIP output. After CMAQ completes its chemistry-transport time step, the `feedback_write` subroutine aggregates aerosol mass concentrations into optically active categories and writes them to a per-processor feedback buffer file (`feed_back_NNN`). On WRF's next radiation call, `feedback_read` retrieves these aerosol fields and injects them into WRF's radiation scheme data structures.

```mermaid
sequenceDiagram
    participant WRF as WRF Model Core
    participant AQPREP as aqprep (twoway_aqprep.F90)
    participant METBUF as MET/GRID Buffer Files
    participant CCTM as CMAQ CCTM Driver
    participant FBWRITE as feedback_write
    participant FBBUF as feed_back buffer
    participant FBREAD as feedback_read
    participant RRTMG as WRF RRTMG Radiation

    WRF->>AQPREP: Call after WRF dynamics step
    AQPREP->>METBUF: Extract & transform WRF fields<br/>T, P, RH, QV, QC, QI, QS, QG, PBL, U10, V10, etc.
    AQPREP->>AQPREP: Compute JACOBF, JACOBM, DENSA_J,<br/>PV, hybrid coordinate transforms
    METBUF-->>CCTM: I/O API files consumed by CMAQ
    CCTM->>CCTM: VDIFF → HADV → ZADV → HDIFF → PHOT → CLDPROC → CHEM → AERO
    CCTM->>FBWRITE: Pass CGRID concentrations
    FBWRITE->>FBWRITE: Aggregate aerosols into:<br/>WS_i/j/k, IS_i/j/k, EC_i/j/k,<br/>SEASALT_i/j/k, WATER_i/j/k,<br/>DIAMETERS, SIGMA, O3
    FBWRITE->>FBBUF: Write per-PE buffer
    FBBUF-->>FBREAD: Read at WRF radiation interval
    FBREAD->>FBREAD: MPI regrid CMAQ → WRF grid
    FBREAD->>RRTMG: Inject mass_ws/mass_in/mass_ec/<br/>mass_ss/mass_h2o/dgn/sig/ozone<br/>into WRF domain structure
    RRTMG->>WRF: Updated shortwave radiation
```

The module decomposition separates concerns into seven distinct compilation units:

| Module | File | Responsibility |
|--------|------|----------------|
| `twoway_data_module` | [twoway_data_module.F90](CCTM/src/twoway/twoway_data_module.F90#L1-L85) | Global data structures: domain maps, MPI communication indices, coupling flags |
| `twoway_header_data_module` | [twoway_header_data_module.F90](CCTM/src/twoway/twoway_header_data_module.F90#L1-L39) | I/O API header constants shared between WRF and CMAQ |
| `twoway_met_param_module` | [twoway_met_param_module.F90](CCTM/src/twoway/twoway_met_param_module.F90#L1-L114) | Variable lists and units for all buffer file types (GRIDCRO2D, METCRO3D, METDOT3D, METCRO2D) |
| `twoway_aqprep` | [twoway_aqprep.F90](CCTM/src/twoway/twoway_aqprep.F90#L1-L2321) | Main WRF-to-CMAQ transformation: field extraction, coordinate conversion, Jacobian computation, buffer file generation |
| `twoway_feedback` | [twoway_feedback.F90](CCTM/src/twoway/twoway_feedback.F90#L1-L647) | CMAQ-to-WRF aerosol feedback: species aggregation, buffer I/O, MPI regridding, WRF domain injection |
| `twoway_cgrid_aerosol_spc_map_module` | [twoway_cgrid_aerosol_spc_map_module.F90](CCTM/src/twoway/twoway_cgrid_aerosol_spc_map_module.F90#L1-L154) | Static species-to-category mapping (water-soluble, insoluble, EC, sea salt, H₂O) and feedback variable list |
| `twoway_rrtmg_aero_optics` | [twoway_rrtmg_aero_optics.F90](CCTM/src/twoway/twoway_rrtmg_aero_optics.F90#L1-L200) | Mie scattering calculations (BHMIE algorithm) for core-shell aerosol optics |
| `twoway_util_module` | [twoway_util_module.F90](CCTM/src/twoway/twoway_util_module.F90#L1-L299) | I/O header setup, GRIDDDESC generation, MPI domain decomposition |

Sources: [CCTM/src/twoway/twoway_aqprep.F90](CCTM/src/twoway/twoway_aqprep.F90#L1-L80), [CCTM/src/twoway/twoway_feedback.F90](CCTM/src/twoway/twoway_feedback.F90#L1-L100), [CCTM/src/twoway/twoway_data_module.F90](CCTM/src/twoway/twoway_data_module.F90#L1-L85)

## Time-Stepping and Call Frequency

The coupling cadence is controlled by the `wrf_cmaq_freq` namelist parameter, which specifies the ratio of WRF time steps to CMAQ time steps. A value of 5 means WRF advances five dynamical steps before CMAQ performs one chemistry-transport step. This ratio exists because CMAQ's chemical mechanism integration is substantially more computationally expensive per time step than WRF's dynamics, and atmospheric chemistry evolves on longer timescales than turbulent mixing.

The driver maintains three independent time-step vectors: `TSTEP(1)` for local output frequency, `TSTEP(2)` for the sci-processor synchronization step (chemistry), and `TSTEP(3)` for the two-way model coupling interval relative to WRF. During initialization, `TSTEP(3)` receives the value from `COUPLE_TSTEP` when running in coupled mode, while standalone CMAQ operates with only `TSTEP(1)`.

```mermaid
gantt
    title WRF-CMAQ Coupling Timeline (wrf_cmaq_freq = 5)
    dateFormat X
    axisFormat %s
    
    section WRF
    Dynamics Step 1 : 0, 60
    Dynamics Step 2 : 60, 120
    Dynamics Step 3 : 120, 180
    Dynamics Step 4 : 180, 240
    Dynamics Step 5 : 240, 300
    
    section CMAQ
    AQPREP extract : crit, 300, 30
    VDIFF/HADV/CHEM : 330, 240
    FEEDBACK write : crit, 570, 30
    
    section WRF Radiation
    feedback_read + RRTMG : crit, 600, 30
    Dynamics Step 6 : 630, 60
```

Sources: [CCTM/src/driver/driver.F](CCTM/src/driver/driver.F#L190-L200), [DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md#L55-L65)

## Aerosol Direct Radiative Feedback

The core scientific capability of the two-way system is the shortwave aerosol direct effect (ADE), where CMAQ-computed aerosol concentrations modify WRF's radiative transfer calculations. The feedback pipeline aggregates 68 CMAQ aerosol species into 22 optically meaningful variables that WRF's RRTMG radiation scheme consumes.

### Feedback Variable Categories

The aerosol species mapping follows the modal aerosol representation (three modes: Aitken, accumulation, coarse), with each mode partitioned by optical refractive index properties:

| Category | Variables | Species Basis | Optical Significance |
|----------|-----------|---------------|---------------------|
| Water-soluble (WS) | WS_1, WS_2, WS_3 | Species with `OptSurr = 'SOLUTE'` in AERO_DATA | High refractive index; strong scattering |
| Water-insoluble (IS) | IS_1, IS_2, IS_3 | Species with `OptSurr = 'DUST'` in AERO_DATA | Lower refractive index; absorption-dominant |
| Elemental carbon | EC_1, EC_2, EC_3 | AECI, AECJ | Primary absorber in shortwave spectrum |
| Sea salt | SEASALT_1, SEASALT_2, SEASALT_3 | ANAJ, ACLJ, ACLK, ASO4K, ASEACAT | Marine scattering contribution |
| Water | WATER_1, WATER_2, WATER_3 | AH2OI, AH2OJ, AH2OK, AORGH2OJ | Hygroscopic growth affects size distribution |
| Size parameters | DIAMETERS_1/2/3, SD_1/2/3 | aeromode_diam, aeromode_lnsg | Mie scattering cross-section calculation |
| Ozone | O3 | O₃ concentration | Photolysis rate feedback |
| Individual species | ASO4I through PMASSCO | 44 species + 3 particle mass totals | Future indirect effect (currently disabled) |

Sources: [CCTM/src/twoway/twoway_cgrid_aerosol_spc_map_module.F90](CCTM/src/twoway/twoway_cgrid_aerosol_spc_map_module.F90#L1-L154), [CCTM/src/twoway/twoway_feedback.F90](CCTM/src/twoway/twoway_feedback.F90#L200-L399)

### Optical Property Computation

The aerosol optics module implements the Bohren-Huffman Mie scattering algorithm (`BHMIE`) to compute extinction efficiency (QEXT), scattering efficiency (QSCA), and asymmetry factor (GSCA) for each aerosol size bin. The algorithm uses Gauss-Hermite quadrature integration (supporting 1, 3, 5, or 9 quadrature points) over the size distribution to integrate single-particle cross-sections to bulk optical properties. The core-shell optics option (`CORE_SHELL_OPTICS`) treats aerosol particles as concentric spheres with distinct core and shell refractive indices, providing more accurate optical properties for internally mixed aerosols compared to volume-mixing approximations used in earlier CMAQ versions.

Sources: [CCTM/src/twoway/twoway_rrtmg_aero_optics.F90](CCTM/src/twoway/twoway_rrtmg_aero_optics.F90#L1-L200), [DOCS/Release_Notes/CMAQ-Release-Notes:-WRF-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-WRF-CMAQ-Coupled-Model.md#L27-L42)

## Meteorological Field Transformation (AQPREP)

The `aqprep` subroutine performs the WRF-to-CMAQ field transformation, replacing the offline MCIP processor. It extracts WRF native variables on both mass (cross) and staggered (dot) grid points, computes diagnostic quantities, and writes five buffer file types:

### Buffer File Inventory

| File Type | Grid Points | Variables | Purpose |
|-----------|-------------|-----------|---------|
| GRIDCRO2D | Cross | LAT, LON, MSFX2, HT, LWMASK, PURB, DLUSE | Static grid definition and land-use |
| GRIDDOT2D | Dot | MSFD2 | Map scale factor on dot grid |
| METCRO3D | Cross | JACOBF, JACOBM, DENSA_J, TA, QV/QC/QR/QI/QS/QG, PRES, DENS, ZH, ZF, UWIND, VWIND, PV | 3D meteorological fields for transport |
| METDOT3D | Dot | UWINDC, VWINDC, UHAT_JD, VHAT_JD | Wind components on dot grid for advection |
| METCRO2D | Cross | PRSFC, USTAR, WSTAR, PBL, RAU, RAF, HFX, RA, RS, WSPD10, GSW, RGRND, RNA, RCA, CFRAC, CLDT, CLDB, WBAR, SNOCOV, VEG, TEMP2, WR, TEMPG, LAI, SLTYP, Q2, SEAICE, + soil properties | 2D surface meteorological fields |

### Key Computational Steps

The transformation pipeline executes the following operations during first-time initialization and each time step:

1. **Grid geometry extraction**: WRF domain projection parameters (Lambert conformal, polar stereographic) are translated to I/O API grid descriptors, including XORIG/YORIG origin coordinates constrained to 5-meter precision for fine-resolution domains.

2. **Hybrid vertical coordinate handling**: For WRF versions ≥ 3.9 with `hybrid_opt = 2`, the system computes full-level and half-level heights (ZF, ZH) from WRF's hybrid sigma-pressure coordinate using the `muhybf` and `muhybh` mass coordinate perturbations.

3. **Jacobian computation**: The transport Jacobian (`JACOBM`) and its square-root variant (`JACOBF`) are computed from the metric tensor determinant, required for mass-conserving advection on curvilinear grids.

4. **Wind field reconstruction**: Mass-point wind components (UWIND, VWIND) are interpolated from WRF's staggered Arakawa C-grid, and potential vorticity (PV) is computed optionally when `CTM_PVO3` is enabled.

5. **Cloud property derivation**: Cloud fraction (CFRAC), cloud base/top heights (CLDB, CLDT), and in-cloud vertical velocity (WBAR) are computed using the `bcldprc_ak` interface, which implements the Pleim cloud parameterization.

6. **MPI domain decomposition**: The WRF-to-CMAQ grid mapping accounts for differing processor layouts through explicit send/recv index computation for cross-grid (C), dot-grid (D), and extended-grid (CE, DE) topologies with configurable halo widths (`TWOWAY_DELTA_X`, `TWOWAY_DELTA_Y`, default 5).

Sources: [CCTM/src/twoway/twoway_aqprep.F90](CCTM/src/twoway/twoway_aqprep.F90#L200-L399), [CCTM/src/twoway/twoway_met_param_module.F90](CCTM/src/twoway/twoway_met_param_module.F90#L1-L114), [CCTM/src/twoway/twoway_util_module.F90](CCTM/src/twoway/twoway_util_module.F90#L1-L200)

## Feedback Data Flow

The CMAQ-to-WRF feedback path operates through a three-phase cycle: aggregation, buffer I/O, and MPI regridding with boundary condition extension.

### Phase 1: Species Aggregation (feedback_write)

At each CMAQ time step, `feedback_write` processes the CGRID concentration array and aggregates species into the 22-variable feedback schema. Water-soluble and water-insoluble species lists are constructed dynamically by scanning the `aero_data` module's `OptSurr` column — species tagged `'SOLUTE'` populate the water-soluble indices while `'DUST'` species populate the insoluble indices. Elemental carbon (AECI, AECJ), sea salt (ANAJ, ACLJ, ACLK, ASO4K, ASEACAT), and water (AH2OI, AH2OJ, AH2OK, AORGH2OJ) are mapped to dedicated positions. Aerosol mode diameters come from `aeromode_diam` and geometric standard deviations from `aeromode_lnsg`, with the coarse-mode sigma_g fixed at 2.2. Ozone concentration is captured at position 22. The remaining 46 positions (23–68) are reserved for aerosol indirect effect species and particle mass totals, currently disabled.

Sources: [CCTM/src/twoway/twoway_feedback.F90](CCTM/src/twoway/twoway_feedback.F90#L200-L399)

### Phase 2: Buffer File I/O

The aggregated data is written to per-processor I/O API files named `feed_back_NNN` where NNN is the zero-padded MPI rank. Each file contains a 4D array dimensioned `(cmaq_c_ncols, cmaq_c_nrows, nlays, n_feedback_var)`. The dry air density field (DENS) is read from the METCRO3D buffer and used for unit normalization when indirect effects are enabled.

### Phase 3: MPI Regridding and Boundary Extension (feedback_read)

Upon WRF's radiation call, `feedback_read` retrieves the feedback data and performs cross-grid communication via `se_cmaq_wrf_comm4`, which maps CMAQ processor subdomains to WRF processor subdomains using precomputed send/recv index arrays. The regridded data is then injected into WRF's domain structure fields (`grid%mass_ws_i`, `grid%mass_in_j`, etc.). Boundary extension replicates edge values into the halo regions (`delta_x`, `delta_y` cells) for north, east, south, and west boundary processors, ensuring WRF's radiation scheme has complete coverage across the domain. An additional copy operation extends the topmost model layer to layer `nlays+1` for WRF's vertical grid requirements.

Sources: [CCTM/src/twoway/twoway_feedback.F90](CCTM/src/twoway/twoway_feedback.F90#L450-L647), [CCTM/src/twoway/twoway_data_module.F90](CCTM/src/twoway/twoway_data_module.F90#L40-L65)

## Runtime Configuration

All two-way coupling options are controlled through WRF's namelist under the `&wrf_cmaq` section. The CMAQ build system must be configured with the `build_twoway` flag enabled, which compiles the `couplewrf.F` adapter and links the twoway modules into the WRF executable.

### Namelist Parameters

| Parameter | Default | Values | Description |
|-----------|---------|--------|-------------|
| `wrf_cmaq_option` | 2 | 0, 1, 2, 3 | Execution mode: 0 = WRF only; 1 = WRF producing MCIP-like files only; 2 = coupled without MCIP files; 3 = coupled with MCIP files |
| `wrf_cmaq_freq` | 5 | integer > 0 | WRF steps per CMAQ step; controls coupling frequency |
| `met_file_tstep` | 10000 | HHMMSS | Time step size for intermediate MCIP-like output files |
| `direct_sw_feedback` | .true. | .true./.false. | Enable/disable aerosol shortwave direct radiative effect |
| `feedback_restart` | .false. | .true./.false. | Whether aerosol feedback information is available in WRF restart file |

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CTM_STDATE` | 0 | CMAQ simulation start date (YYYYDDD) |
| `CTM_STTIME` | 0 | CMAQ simulation start time (HHMMSS) |
| `CTM_PVO3` | .false. | Enable potential vorticity calculation |
| `TWOWAY_DELTA_X` | 5 | Halo width in X direction for grid extension |
| `TWOWAY_DELTA_Y` | 5 | Halo width in Y direction for grid extension |
| `FILE_TIME_STEP` | 10000 | Time step for intermediate file output (HHMMSS) |
| `SD_TIME_SERIES` | .false. | Enable sub-domain time series capture |
| `GRIDDESC` | ' ' | GRIDDDESC file path for grid definition output |
| `GRID_NAME` | ' ' | Grid name string for GRIDDDESC output |
| `WRF_LC_REF_LAT` | 0.0 | Reference latitude for Lambert conformal origin adjustment |

Sources: [DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md#L55-L80), [CCTM/src/twoway/twoway_init_env_vars.F90](CCTM/src/twoway/twoway_init_env_vars.F90#L1-L74)

## Build Process

The two-way model construction integrates CMAQ into the WRF build tree. CMAQ is compiled first with `build_twoway` enabled in the build script, then the compiled object tree is moved into the WRF directory structure. The WRF build system detects the `WRF_CMAQ` environment variable and includes the CMAQ coupling modules in the compilation.

```mermaid
flowchart LR
    A[Download WRF v4.4-4.5.1] --> B[Download CMAQ v5.5]
    B --> C[Build CMAQ with<br/>build_twoway = true]
    C --> D[Move BLD* → WRF/cmaq/]
    D --> E[Set WRF_CMAQ = 1]
    E --> F[Set IOAPI path]
    F --> G[configure WRF em_real]
    G --> H[compile WRF]
    H --> I[Single coupled executable]
    
    style C fill:#e1f5e1
    style I fill:#fff3cd
```

Critical environment requirements:
- `WRF_CMAQ = 1` must be set during both compilation and execution
- `IOAPI` must point to the I/O API library installation before running `configure`
- `WRFIO_NCD_LARGE_FILE_SUPPORT = 1` enables large file support for netCDF

Sources: [DOCS/Release_Notes/CMAQ-Release-Notes:-WRF-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-WRF-CMAQ-Coupled-Model.md#L44-L70)

## Version Compatibility and Known Issues

The WRF-CMAQ v5.5 system is validated with WRF versions 4.4 through 4.5.1, using chemical mechanisms CB6r5 and CRACMMv1 with the M3DRY dry deposition scheme. A critical compatibility issue exists with WRF versions 4.5.2 and later due to a PR in the WRF repository that modifies `wrf_tsin.F` and `module_domain_type.F`, causing runtime errors in the coupled system. The workaround requires reverting these two files to their WRF 4.5.1 versions.

A significant bug in the CMAQ v5.3 series affected the `feedback_read` subroutine's looping logic for aerosol feedback assignment to the WRF grid structure. The outer loop incorrectly used `NLAYS3D` — an I/O API internal variable that gets modified during subsequent subroutine calls — instead of the captured local layer count. This caused the top atmospheric layer + 1 to receive incorrect aerosol values, corrupting the radiative feedback calculation. The fix in CMAQ v5.4 preserves the layer count in `loc_nlays` and uses this stable value throughout the feedback injection loop.

Sources: [DOCS/Release_Notes/CMAQ-Release-Notes:-WRF-CMAQ-Coupled-Model.md](DOCS/Release_Notes/CMAQ-Release-Notes:-WRF-CMAQ-Coupled-Model.md#L1-L81)

## Scientific Evaluation

The coupled system has been evaluated across multiple spatial and temporal scales. Aerosol optics calculations were validated against the Carbonaceous Aerosol and Radiation Effects Study (CARES) field campaign data using a single-column model configuration. Long-term hemispheric simulations (1990–2010) demonstrated the system's ability to reproduce historical trends in tropospheric aerosol burden, aerosol optical depth, and clear-sky shortwave radiation, with comparison to NASA CERES satellite retrievals confirming decreasing radiation trends in the eastern U.S. and increasing trends in eastern China attributable to aerosol forcing. Hemispheric-scale simulations revealed that aerosol cooling effects enhance surface PM2.5 concentrations in heavily polluted regions through increased atmospheric stability, with implications for air quality management under emission reduction scenarios.

Sources: [DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md](DOCS/Users_Guide/CMAQ_UG_ch13_WRF-CMAQ.md#L30-L50)

## Integration with CCTM Driver

Within the CMAQ driver, the two-way system is guarded by the `#ifdef twoway` preprocessor directive. The driver initializes time-step vectors differently for coupled operation, with `TSTEP(3)` carrying the coupling interval. At the end of each output step, the sub-domain time series feature (`SD_TIME_SERIES`) can capture concentration evolution for user-specified species in a predefined spatial window. The couple/decoouple routines in `sciproc.F` handle unit conversion for transport: `COUPLE` converts aerosol mass from µg/m³ to kg/m³ using the density-weighted Jacobian before advection, and `DECOUPLE` reverses the transformation afterward for chemistry and cloud processing.

Sources: [CCTM/src/driver/driver.F](CCTM/src/driver/driver.F#L330-L400), [CCTM/src/driver/sciproc.F](CCTM/src/driver/sciproc.F#L240-L280), [CCTM/src/couple/gencoor_wrf_cons/couplewrf.F](CCTM/src/couple/gencoor_wrf_cons/couplewrf.F#L1-L200)

## Next Steps

For hands-on experience with the coupled system, proceed to the [WRF-CMAQ Benchmark Tutorial](wrf-cmaq-benchmark-tutorial) for step-by-step build and execution instructions. To understand the global-scale coupling alternative, see [MPAS-CMAQ Global Simulations](mpas-cmaq-global-simulations). For the chemistry mechanisms validated in two-way mode, reference [CB6, RACM, and SAPRC Mechanisms](cb6-racm-and-saprc-mechanisms) and [CRACMM](cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism).