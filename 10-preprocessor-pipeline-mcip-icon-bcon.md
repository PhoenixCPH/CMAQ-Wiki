The CMAQ preprocessor pipeline transforms raw meteorological model output and chemical concentration data into structured inputs that the Chemistry Transport Model (CCTM) can consume. Three core programs — **MCIP**, **ICON**, and **BCON** — operate sequentially to prepare the meteorological fields, initial chemical conditions, and lateral boundary conditions required for every simulation. Understanding this pipeline is essential because errors in preprocessing propagate directly into CCTM results, and the output file formats dictate how the chemistry solver interprets its computational domain.

Sources: [PREP/README.md](PREP/README.md#L1-L15), [PREP/mcip/README.md](PREP/mcip/README.md#L1-L30), [PREP/icon/README.md](PREP/icon/README.md#L1-L20), [PREP/bcon/README.md](PREP/bcon/README.md#L1-L20)

## Architectural Overview

The preprocessing pipeline follows a strict dependency chain: MCIP must execute first to generate the grid definition and meteorological files; ICON and BCON then consume MCIP outputs alongside optional CCTM concentration files to produce initial and boundary condition files respectively. All three programs share a common I/O strategy built on the Models-3 I/O API library, which provides a uniform interface for reading and writing gridded atmospheric data in either I/O API native format or netCDF.

```mermaid
flowchart TD
    WRF["WRF Output\n(netCDF history files)"] -->|InMetFiles| MCIP["MCIP\nMeteorology-Chemistry Interface"]
    WRF_GEO["WRF Geogrid\n(optional)"] -->|InGeoFile| MCIP

    MCIP -->|GRIDDESC| ICON["ICON\nInitial Conditions"]
    MCIP -->|GRIDDESC| BCON["BCON\nBoundary Conditions"]
    MCIP -->|MET_CRO_3D_FIN| ICON
    MCIP -->|MET_BDY_3D_FIN| BCON

    CCTM_CONC["CCTM CONC file\n(optional, regrid mode)"] --> ICON
    CCTM_CONC --> BCON
    ASCII_PROF["ASCII vertical profiles\n(profile mode)"] --> ICON
    ASCII_PROF --> BCON

    ICON -->|INIT_CONC_1| CCTM["CCTM\nChemistry Transport Model"]
    BCON -->|BNDY_CONC_1| CCTM
    MCIP -->|MET_CRO_2D\nMET_CRO_3D\nGRID_CRO_2D\nGRID_CRO_3D| CCTM

    classDef mcip fill:#e1f5fe,stroke:#01579b
    classDef icon fill:#e8f5e9,stroke:#1b5e20
    classDef bcon fill:#fff3e0,stroke:#e65100
    classDef cctm fill:#fce4ec,stroke:#880e4f
    classDef data fill:#f5f5f5,stroke:#616161

    class MCIP mcip
    class ICON icon
    class BCON bcon
    class CCTM cctm
    class WRF,WRF_GEO,CCTM_CONC,ASCII_PROF data
```

The diagram reveals a fundamental design principle: **MCIP owns the grid definition**. Every downstream component derives its spatial structure from the `GRIDDESC` file and the meteorological layer structure that MCIP produces. ICON and BCON are structurally symmetric — they share nearly identical source code organization and the same dual-mode architecture (`regrid` vs. `profile`). This symmetry is intentional; both programs solve the same interpolation problem, only applied to different spatial domains (full grid vs. boundary perimeter).

Sources: [PREP/mcip/src/mcip.f90](PREP/mcip/src/mcip.f90#L60-L165), [PREP/icon/src/common/icon.F](PREP/icon/src/common/icon.F#L76-L145), [PREP/bcon/src/common/bcon.F](PREP/bcon/src/common/bcon.F#L76-L140)

## MCIP: Meteorology-Chemistry Interface Processor

MCIP is the foundational component of the preprocessing pipeline. It ingests WRF-ARW output files and produces the complete set of meteorological and geospatial data that CCTM requires. Unlike the rest of CMAQ, MCIP is driven by Fortran namelist variables set at runtime rather than environment variables, giving it a distinct configuration model.

### Processing Pipeline

MCIP's execution follows a well-defined sequence within its main program loop:

1. **Initialization** — I/O API setup and namelist parsing via `readnml`
2. **Domain setup** — grid definition extraction from WRF via `setup` and `setgriddefs`
3. **Memory allocation** — separate allocation for meteorology (`alloc_met`), intermediate (`alloc_x`), and CTM-target (`alloc_ctm`) arrays
4. **Time loop** — for each output time step:
   - `getmet` reads WRF history files
   - `statflds` processes time-independent fields (only on first iteration)
   - `gridproc` parses and processes time-independent data
   - `dynflds` computes time-varying fields on the MCIP grid
   - `ctmproc` derives CCTM-specific meteorological variables (Jacobians, density, wind components on staggered grids)
   - `gridout` and `ctmout` write output files

```mermaid
flowchart LR
    subgraph MCIP_TimeLoop["MCIP Time Loop"]
        A["getmet\nRead WRF history"] --> B{first?}
        B -->|Yes| C["statflds\nTime-independent fields"]
        B -->|No| D["dynflds\nTime-varying fields"]
        C --> E["gridproc\nParse static data"]
        E --> D
        D --> F["ctmproc\nDerive CCTM variables"]
        F --> G["gridout\nWrite static files"]
        F --> H["ctmout\nWrite time-varying files"]
        G --> I{"mcip_next > mcip_end?"}
        H --> I
        I -->|No| A
    end

    style A fill:#e3f2fd
    style C fill:#e8f5e9
    style D fill:#e8f5e9
    style F fill:#fff3e0
    style G fill:#f3e5f5
    style H fill:#f3e5f5
```

The `ctmproc` subroutine is the computational core. It computes the Jacobian of the coordinate transformation, air density on model layers, and interpolates wind components between the WRF mass-point grid and the Arakawa C-staggered grid that CCTM uses. The subroutine also handles optional outputs including potential vorticity (controlled by `LPV`), vertical velocities (`LWOUT`), and B-grid wind components (`LUVBOUT`).

Sources: [PREP/mcip/src/mcip.f90](PREP/mcip/src/mcip.f90#L80-L160), [PREP/mcip/src/ctmproc.f90](PREP/mcip/src/ctmproc.f90#L55-L100), [PREP/mcip/src/gridproc.f90](PREP/mcip/src/gridproc.f90#L35-L80)

### Output File Taxonomy

MCIP produces a structured set of output files, each serving a specific purpose in the CCTM execution:

| File | Type | Temporal | Content |
|------|------|----------|---------|
| `GRIDDESC` | ASCII | Static | Grid coordinate system definition (projection, origin, cell size) |
| `GRID_CRO_2D` | I/O API | Static | 2-D cross-point geospatial fields (lat/lon, terrain, land use, map factors) |
| `GRID_CRO_3D` | I/O API | Static | 3-D cross-point geospatial fields (fractional land use by category) |
| `GRID_BDY_2D` | I/O API | Static | 2-D boundary-cell geospatial fields |
| `GRID_DOT_2D` | I/O API | Static | 2-D dot-point (mass-point) geospatial fields |
| `MET_CRO_2D` | I/O API | Time-varying | 2-D cross-point meteorology (surface pressure, temperature, humidity, wind, radiation) |
| `MET_CRO_3D` | I/O API | Time-varying | 3-D cross-point meteorology (temperature, humidity, wind, pressure on full model layers) |
| `MET_BDY_3D` | I/O API | Time-varying | 3-D boundary-cell meteorology (perimeter layer for lateral BCs) |
| `MET_DOT_3D` | I/O API | Time-varying | 3-D dot-point meteorology |
| `LUFRAC_CRO` | I/O API | Static | Fractional land use by category (conditional on WRF input) |
| `SOI_CRO` | I/O API | Static | Soil properties by layer (conditional on land-surface model) |
| `mcip.nc` | netCDF | Both | Combined 2-D output (when `IOFORM=2`) |
| `mcip_bdy.nc` | netCDF | Both | Boundary output in netCDF (when `IOFORM=2`) |

The cross-point (C-grid) vs. dot-point (mass-point) distinction reflects the Arakawa staggering convention. CCTM reads variables from the appropriate grid type depending on whether the variable is defined at cell centers or cell corners.

Sources: [PREP/mcip/README.md](PREP/mcip/README.md#L80-L120)

### Domain Trimming and Windowing

MCIP provides two mechanisms for controlling the output domain size relative to the input WRF domain. The `BTRIM` parameter removes a fixed number of boundary cells from each side:

- **`BTRIM = 5`** (default): Removes WRF lateral boundary sponge zones, which is the recommended setting for standard simulations
- **`BTRIM = 0`**: Uses the full WRF domain extent
- **`BTRIM = -1`**: Activates windowing mode, where `X0`, `Y0`, `NCOLS`, and `NROWS` define an arbitrary rectangular subset

The effective output domain size is calculated as `2*BTRIM + 2*NTHIK + 1` cells smaller than the input, where `NTHIK` is the lateral boundary thickness inherited from the CCTM configuration. The additional +1 accounts for the conversion from WRF grid points (dot points) to grid cells (cross points).

Sources: [PREP/mcip/README.md](PREP/mcip/README.md#L65-L75), [PREP/mcip/src/readnml.f90](PREP/mcip/src/readnml.f90#L70-L100)

## ICON: Initial Conditions Processor

ICON generates the chemical concentration field that CCTM uses at simulation start. The program operates in two mutually exclusive modes, selected by the `ICTYPE` environment variable.

### Mode Architecture

```mermaid
flowchart TD
    ENV["ICTYPE environment variable"] --> Decision{"Which mode?"}
    Decision -->|"regrid"| Regrid["Regrid Mode\nExtract from CCTM CONC file"]
    Decision -->|"profile"| Profile["Profile Mode\nRead ASCII vertical profiles"]

    Regrid --> R1["Read CTM_CONC_1\n(I/O API concentration file)"]
    Regrid --> R2["Check grid consistency\nvia CK_CTM_FLS"]
    Regrid --> R3["Vertical interpolation\nvia M3_VINTERP"]
    Regrid --> R4["Write INIT_CONC_1\n(output IC file)"]

    Profile --> P1["Read IC_PROFILE\n(ASCII CSV)"]
    Profile --> P2["Map species to mechanism\nvia namelist"]
    Profile --> P3["Apply profile to all\ncells uniformly"]
    Profile --> P4["Write INIT_CONC_1\n(output IC file)"]

    R1 -.->|"Needs"| MET_FIN["MET_CRO_3D_FIN\nfrom MCIP"]
    P1 -.->|"Needs"| MET_FIN

    classDef regrid fill:#e1f5fe
    classDef profile fill:#e8f5e9
    class Regrid regrid
    class Profile profile
```

**Regrid mode** extracts concentration data from an existing CCTM output file (`CTM_CONC_1`). This mode supports three spatial configurations: same-grid extraction (windowing), nested-domain refinement (coarse-to-fine interpolation), and temporal extraction from multi-timestep files. The driver subroutine `M3_INIC` opens the concentration files, validates grid and species consistency, performs vertical coordinate interpolation if the source and target vertical structures differ, and writes the output `INIT_CONC_1` file.

**Profile mode** reads user-supplied ASCII files containing vertical concentration profiles. ICON applies these profiles uniformly across all horizontal grid cells, producing spatially homogeneous initial conditions. Sample profile files for common mechanisms (CB6, RACM, SAPRC) are distributed in the `PREP/icon/src/profile/` directory, derived from hemispheric CMAQ simulations.

Sources: [PREP/icon/src/common/icon.F](PREP/icon/src/common/icon.F#L65-L85), [PREP/icon/src/m3conc/m3_driver.F](PREP/icon/src/m3conc/m3_driver.F#L30-L65), [PREP/icon/README.md](PREP/icon/README.md#L6-L25)

### Input File Requirements by Mode

| File | Regrid Mode | Profile Mode | Source |
|------|:-----------:|:------------:|--------|
| `GRIDDESC` | Required | Required | MCIP output |
| `CTM_CONC_1` | Required | Not used | Previous CCTM run |
| `MET_CRO_3D_CRS` | Required (nested) | Not used | MCIP (coarse grid) |
| `MET_CRO_3D_FIN` | Required | Required | MCIP (target grid) |
| `IC_PROFILE` | Not used | Required | User-supplied ASCII |

Sources: [PREP/icon/README.md](PREP/icon/README.md#L35-L60)

## BCON: Boundary Conditions Processor

BCON mirrors ICON's architecture but operates on the lateral boundary perimeter of the modeling domain rather than the full grid. The output file `BNDY_CONC_1` provides time-varying chemical concentrations along all four horizontal boundaries of the CCTM domain, which the model uses to advect mass into and out of the computational area.

### Structural Symmetry with ICON

BCON and ICON share identical source code patterns:

- Same module structure (`common/`, `m3conc/`, `profile/`, `tracer/`)
- Same dual-mode architecture (`regrid` vs. `profile`, selected by `BCTYPE`)
- Same horizontal and vertical grid initialization (`HGRD_INIT`, `VGRD_INIT`)
- Same I/O API integration pattern

The key difference lies in the spatial domain: BCON reads `MET_BDY_3D_FIN` (boundary meteorology) instead of `MET_CRO_3D_FIN`, and writes `BNDY_CONC_1` in BNDARY3 file type rather than GRDDED3.

### Time-Dependent Boundary Conditions

When operating in regrid mode with a time-stepped input CONC file, BCON produces time-varying boundary conditions. The `SDATE`, `STIME`, and `RUNLEN` environment variables control the temporal extraction window. If the input CONC file has a zero timestep, BCON produces a single time-slice that CCTM will use as a static boundary throughout the simulation.

For nested-domain simulations, BCON extracts boundary data from the parent domain's CCTM output, performing horizontal interpolation from the coarse grid to the fine grid boundary. When the vertical coordinate systems differ between parent and child domains, BCON performs vertical interpolation using the same height/pressure-based method as ICON.

Sources: [PREP/bcon/src/common/bcon.F](PREP/bcon/src/common/bcon.F#L65-L85), [PREP/bcon/src/m3conc/m3_driver.F](PREP/bcon/src/m3conc/m3_driver.F#L30-L70), [PREP/bcon/README.md](PREP/bcon/README.md#L6-L25)

## Mechanism Mapping with COMBINE

When initial or boundary conditions are derived from CCTM output that uses a different chemical mechanism than the target simulation, species concentrations must be mapped between mechanisms. CMAQ provides mechanism mapping files in `PREP/bcon/map2mech/` and `PREP/icon/map2mech/` that define the species correspondence rules.

The mapping process uses the COMBINE postprocessor utility rather than ICON or BCON directly. Users set the `SPECIES_DEF` environment variable to select a mapping file, such as `SpecDef_racm_ae6_aq_derived_from_cb6r3m_ae7_kmtbr.txt`, which specifies how CB6 species map to RACM species. Available mapping definitions cover transitions between CB6, RACM, SAPRC, and CRACMM mechanisms.

Sources: [PREP/bcon/map2mech/run_combine_mechanism_mapping.csh](PREP/bcon/map2mech/run_combine_mechanism_mapping.csh#L20-L45)

## Configuration Summary

### MCIP Runtime Variables

MCIP uses Fortran namelist variables set through the run script rather than direct environment variables. Key configuration parameters include:

| Variable | Default | Purpose |
|----------|---------|---------|
| `APPL` | None | Application/scenario identifier for file naming |
| `BTRIM` | 5 | Boundary cells to trim from WRF domain |
| `INTVL` | 60 | Output interval in minutes |
| `MCIP_START` / `MCIP_END` | None | Temporal extraction window (YYYY-MM-DD-HH:MM:SS.SSSS) |
| `IOFORM` | 1 | Output format: 1 = I/O API, 2 = netCDF |
| `LPV` | 0 | Compute potential vorticity (required for STE) |
| `LWOUT` | 0 | Output vertical velocity |
| `LUVBOUT` | 0 | Output B-grid wind components |

### ICON and BCON Environment Variables

ICON and BCON use environment variables for runtime configuration:

| Variable | ICON | BCON | Purpose |
|----------|:----:|:----:|---------|
| `ICTYPE` / `BCTYPE` | Required | Required | Processing mode: `regrid` or `profile` |
| `VRSN` | Required | Required | Version identifier (must match build) |
| `APPL` | Required | Required | Application identifier |
| `GRID_NAME` | Required | Required | Grid definition name from GRIDDESC |
| `SDATE` / `STIME` | Optional | Optional | Extraction start date/time (auto-detected if unset) |
| `RUNLEN` | N/A | Optional | Extraction duration (BCON only) |
| `IOAPI_ISPH` | Optional | Optional | Spheroid type (default: 20) |
| `IOAPI_OFFSET_64` | Optional | Optional | Enable large file support for >2GB timesteps |

Sources: [PREP/mcip/README.md](PREP/mcip/README.md#L35-L75), [PREP/icon/README.md](PREP/icon/README.md#L28-L45), [PREP/bcon/README.md](PREP/bcon/README.md#L28-L55)

## Execution Sequence

A standard preprocessing workflow follows this order:

```mermaid
flowchart LR
    subgraph Step1["Step 1: MCIP"]
        A1["Compile MCIP\nmake"] --> A2["Run MCIP\nrun_mcip.csh"]
        A2 --> A3["Verify outputs:\nGRIDDESC, MET_*, GRID_*"]
    end

    subgraph Step2["Step 2: ICON"]
        B1["Compile ICON\nbldit_icon.csh"] --> B2["Run ICON\nrun_icon.csh"]
        B2 --> B3["Verify output:\nINIT_CONC_1"]
    end

    subgraph Step3["Step 3: BCON"]
        C1["Compile BCON\nbldit_bcon.csh"] --> C2["Run BCON\nrun_bcon.csh"]
        C2 --> C3["Verify output:\nBNDY_CONC_1"]
    end

    Step1 --> Step2
    Step1 --> Step3
    Step2 --> CCTM_Run["Step 4: Run CCTM"]
    Step3 --> CCTM_Run
```

Each program must complete without errors before proceeding. The log files (`run_mcip.log`, `run_icon.log`, `run_bcon.log`) should be checked for the completion message and any warnings about missing variables or grid inconsistencies.

Sources: [PREP/mcip/README.md](PREP/mcip/README.md#L130-L150), [PREP/icon/README.md](PREP/icon/README.md#L85-L98), [PREP/bcon/README.md](PREP/bcon/README.md#L95-L112)

## Next Steps

With the preprocessor pipeline complete, the simulation is ready for execution. Continue to [Postprocessing and Model Evaluation Tools](11-postprocessing-and-model-evaluation-tools) to understand how CCTM outputs are analyzed, or explore [Chemical Mechanism Compilation Workflow](12-chemical-mechanism-compilation-workflow) to understand how mechanism definitions interact with ICON and BCON species mapping. For users setting up their first simulation, [Benchmark Tutorial Walkthrough](6-benchmark-tutorial-walkthrough) provides a complete end-to-end example.