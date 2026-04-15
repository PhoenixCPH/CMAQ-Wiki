Inline emissions processing in CMAQ computes pollutant release rates dynamically during simulation time steps, eliminating the need for pre-computed, externally speciated emission files. The system integrates meteorology-driven calculations for biogenic VOCs, wind-blown dust, lightning NOx, marine gas emissions, and sea-spray aerosols directly within the Chemistry-Transport Model (CCTM), while also managing offline gridded and point source inputs through the Detailed Emissions Scaling, Isolation and Diagnostics (DESID) module. This page documents the architecture, emission stream types, and integration patterns that enable inline emission computation.

## Architectural Overview

Inline emissions processing follows a two-phase pattern: initialization at model start-up and time-stepped computation during the science integration loop. All emission types—whether computed inline or read from external files—are unified through the DESID abstraction layer, which maps heterogeneous source data onto a common internal representation before injection into the vertical diffusion operator.

```mermaid
graph TB
    subgraph "Driver Layer"
        DRIVER[CMAQ_DRIVER]
        SCIPROC[SCIPROC]
        ELMO[ELMO_DRIVER]
    end

    subgraph "DESID Orchestration"
        DESID_INIT[DESID_INIT]
        DESID_DRV[DESID_DRIVER]
        DESID_GET[DESID_GET_EMIS]
    end

    subgraph "Inline Emission Modules"
        BEIS[BEIS_DEFN / BEIS]
        MEGAN[MEGAN_DEFN]
        DUST[DUST_EMIS]
        LTNG[LTNG_DEFN]
        MGE[MGEMIS]
        SSE[SSEMIS]
    end

    subgraph "Offline Emission Modules"
        GR3D[GR3D - Gridded Area]
        PT3D[PT3D_DEFN - Point Sources]
    end

    subgraph "Unified Output"
        VDEMIS[VDEMIS_DIFF]
        VDIFF[VDIFF Operator]
    end

    DRIVER --> DESID_INIT
    SCIPROC --> DESID_DRV
    DESID_DRV --> DESID_GET

    DESID_GET --> BEIS
    DESID_GET --> MEGAN
    DESID_GET --> DUST
    DESID_GET --> LTNG
    DESID_GET --> MGE
    DESID_GET --> SSE
    DESID_GET --> GR3D
    DESID_GET --> PT3D

    BEIS --> VDEMIS
    MEGAN --> VDEMIS
    DUST --> VDEMIS
    LTNG --> VDEMIS
    MGE --> VDEMIS
    SSE --> VDEMIS
    GR3D --> VDEMIS
    PT3D --> VDEMIS

    VDEMIS --> VDIFF
```

Sources: [driver.F](CCTM/src/driver/driver.F#L1-L50), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L290-L378), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L400-L420)

## Emission Stream Taxonomy

CMAQ categorizes emission sources into distinct stream types, each with a dedicated module and stream index. The taxonomy determines how emissions are computed, what meteorological inputs they require, and how they map to transported species.

| Stream Type | Module | Index Variable | Species Count | Key Input Dependencies |
|---|---|---|---|---|
| Gridded Area (offline) | GR3D (within desid_module) | `IGSRM(:)` | File-dependent | SMOKE-generated emission files |
| Point Sources (3D) | PT3D_DEFN | `IPSRM(:)` | File-dependent | Stack parameters, plume rise meteorology |
| Biogenic (BEIS) | BEIS_DEFN | `IBIOSRM` | ~30 (mechanism-dependent) | Temperature, PAR, LAI, land use |
| Biogenic (MEGAN) | MEGAN_DEFN | `IMIOGSRM` | ~100+ (mechanism-dependent) | Temperature, solar radiation, soil moisture, LAI |
| Lightning NO | LTNG_DEFN | `ILTSRM` | 1 (NO) | Convective rainfall, NLDN flashes |
| Marine Gas | MGEMIS | `IMGSRM` | 12 | Sea surface temp, wind speed, sea ice, chlorophyll |
| Sea-Spray Aerosol | SSEMIS | `ISEASRM` | Mechanism-dependent | Wind speed at 10m, sea surface temperature |
| Wind-Blown Dust | DUST_EMIS | `IDUSTSRM` | 4 (ANUMJ, ANUMK, ASRFJ, ASRFK + mass) | Friction velocity, soil moisture, land use |

Sources: [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L140-L145), [BEIS_DEFN.F](CCTM/src/emis/emis/BEIS_DEFN.F#L30-L35), [MEGAN_DEFN.F](CCTM/src/biog/megan3/MEGAN_DEFN.F#L28-L32), [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L62-L67), [MGEMIS.F](CCTM/src/emis/emis/MGEMIS.F#L38-L55), [SSEMIS.F](CCTM/src/emis/emis/SSEMIS.F#L33-L38), [DUST_EMIS.F](CCTM/src/emis/emis/DUST_EMIS.F#L45-L48)

## Initialization Sequence

The emission system initializes in two stages. First, `DESID_INIT` establishes the computational grid geometry (cell areas, heights, volumes) and discovers all configured emission streams from the namelist input. Second, each inline module's initialization routine is invoked to allocate emission arrays and parse speciation profiles.

The initialization order reflects dependency relationships: biogenic speciation profiles must be resolved before species arrays can be allocated, and point source meteorology interpolation requires grid geometry to be defined first.

```mermaid
sequenceDiagram
    participant Driver as CMAQ_DRIVER
    participant DESID as DESID_MODULE
    participant Geometry as Grid Geometry
    participant BEIS as BEIS_DEFN
    participant MEGAN as MEGAN_DEFN
    participant DUST as DUST_EMIS
    participant LTNG as LTNG_DEFN
    participant MGE as MGEMIS
    participant SSE as SSEMIS
    participant PT3D as PT3D_DEFN

    Driver->>DESID: DESID_INIT(JDATE, JTIME, TSTEP)
    DESID->>Geometry: Allocate CELLAREA, CELLHGT, CELLVOL
    DESID->>DESID: DESID_INIT_STREAMS (parse namelist)
    DESID->>DESID: DESID_OPEN_GR3D (area files)
    
    DESID->>PT3D: PT3D_INIT
    DESID->>BEIS: BEIS_INIT
    BEIS->>BEIS: BIOG_INIT (parse GSPRO)
    BEIS-->>DESID: VDEMIS_BI allocated
    
    DESID->>MEGAN: MEGAN_INIT
    MEGAN-->>DESID: VDEMIS_ME allocated
    
    DESID->>LTNG: LTNG_INIT
    DESID->>MGE: MGEMIS_INIT
    DESID->>SSE: SSEMIS_INIT
    DESID->>DUST: DUST_EMIS_INIT
    
    DESID-->>Driver: Initialization complete
```

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L70-L200), [BEIS_DEFN.F](CCTM/src/emis/emis/BEIS_DEFN.F#L40-L90), [MEGAN_DEFN.F](CCTM/src/biog/megan3/MEGAN_DEFN.F#L35-L80), [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L100-L160)

## Biogenic Emissions: BEIS and MEGAN

Two parallel biogenic emission models are available, each with distinct computational approaches and environmental dependencies.

**BEIS (Biogenics Emissions Inventory System)** calculates emissions using a semi-empirical framework driven by surface temperature, photosynthetically active radiation (PAR), and leaf area index (LAI). The core algorithm applies correction factors for canopy temperature, soil moisture, and NO availability to baseline emission potentials stored in speciation profile files. BEIS supports land-use-type-specific emission factors through the `BIOTYPES` classification system, with species mapping handled by the `BIOG_INIT` routine that parses the GSPRO file.

The BEIS computation loop iterates over grid cells, computing leaf energy balance to derive sunlit and shaded leaf temperatures, then applying temperature-dependent activity factors to each biogenic pollutant. Isoprene emissions receive special treatment with both sunlit and shaded canopy components, while monoterpenes and other VOCs follow simpler temperature-only dependencies.

**MEGAN (Model of Emissions of Gases and Aerosols from Nature)** implements a more mechanistic approach with explicit representation of light-dependent and temperature-dependent emission activity factors across multiple vegetation categories. MEGAN requires additional inputs including soil moisture, previous and current LAI values, and detailed canopy radiative transfer calculations for sunlit/shaded leaf fractions and photosynthetic photon flux density (PPFD).

Sources: [BEIS_DEFN.F](CCTM/src/emis/emis/BEIS_DEFN.F#L95-L147), [beis.F](CCTM/src/biog/beis4/beis.F#L50-L120), [MEGAN_DEFN.F](CCTM/src/biog/megan3/MEGAN_DEFN.F#L85-L200), [BIOG_EMIS.F](CCTM/src/emis/emis/BIOG_EMIS.F#L60-L100)

## Lightning NOx Production

Lightning NO emissions are computed using one of two approaches: inline calculation from convective rainfall and cloud-to-ground flash data, or reading from pre-computed files. The inline mode (`LTNG_FNAME = 'INLINE'`) derives NO production rates from convective precipitation fields using a log-linear relationship with the RC (convective rainfall) variable from meteorological input.

The vertical distribution of lightning NO follows a prescribed profile scaled by cloud top height, with emissions allocated across model layers based on pressure coordinates. The module supports both NLDN (National Lightning Detection Network) strike data assimilation and purely meteorology-driven estimation.

Sources: [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L60-L130), [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L160-L220)

## Marine and Oceanic Emissions

Marine gas emissions and sea-spray aerosol emissions represent two distinct oceanic source types computed inline from sea-surface meteorological conditions.

**Marine gas emissions** (MGEMIS) compute fluxes of halogenated compounds (CH₃I, I₂, HOI) and dimethyl sulfide (DMS) based on sea surface temperature, 10-meter wind speed, sea ice fraction, and chlorophyll concentration. The module handles 12 marine species with molecular weights and speciation mappings defined at compile time. Gas transfer velocities are computed using wind-speed-dependent parameterizations with sea ice masking.

**Sea-spray aerosol emissions** (SSEMIS) compute mass, number, and surface area fluxes using lognormal size distributions fit to the Gong (2003) open-ocean flux function. The module maintains 136-element lookup tables for geometric mean diameters, geometric standard deviations, and number flux coefficients across the relevant humidity range. Sea-spray emissions are computed for accumulation and coarse modes separately, with mode-specific scaling factors available for DESID-based adjustments.

Sources: [MGEMIS.F](CCTM/src/emis/emis/MGEMIS.F#L30-L70), [SSEMIS.F](CCTM/src/emis/emis/SSEMIS.F#L30-L80), [SSEMIS.F](CCTM/src/emis/emis/SSEMIS.F#L100-L150)

## Wind-Blown Dust Emissions

Wind-blown dust emissions are computed from threshold friction velocity theory, with the module extracting land-use categories from BELD (Biogenic Emissions Landuse Database) or WRF land-surface model output to identify erodible surfaces. The emission calculation incorporates soil texture (clay, silt, sand fractions), soil moisture suppression, vegetation cover fraction, and surface roughness length adjustments.

The dust module partitions total emissions into accumulation mode (7% mass fraction) and coarse mode (93% mass fraction) using lognormal distributions with prescribed geometric mean diameters. Diagnostic output includes land-use-specific emission rates, threshold friction velocities, vertical-to-horizontal flux ratios, and mode-resolved number and surface area fluxes.

Sources: [DUST_EMIS.F](CCTM/src/emis/emis/DUST_EMIS.F#L35-L80), [DUST_EMIS.F](CCTM/src/emis/emis/DUST_EMIS.F#L80-L130)

## Point Source Emissions and Plume Rise

Point source emissions are processed through the PT3D_DEFN module, which reads hourly stack emissions files and performs plume-rise calculations to allocate emissions across model layers. The module supports both conventional point sources and wildfire emissions, with Briggs buoyancy flux calculations for plume height estimation.

The plume-rise algorithm interpolates meteorological variables (wind speed, temperature gradient, surface pressure) from cross-point and dot-point grids to stack locations, then computes layer fractions using bilinear interpolation. Wildfire sources use acres burned and buoyancy flux parameters to determine effective release heights.

Sources: [PT3D_DEFN.F](CCTM/src/emis/emis/PT3D_DEFN.F#L30-L80), [PT3D_DEFN.F](CCTM/src/emis/emis/PT3D_DEFN.F#L100-L150)

## DESID: Emission Scaling and Control

The DESID module provides a comprehensive framework for emission manipulation, supporting per-stream scaling factors, region-based adjustments, species mapping, and diagnostic output. The control interface is defined through a namelist file (`CMAQ_Control_DESID.nml`) with sections for area normalization, size distribution specification, region definitions, stream families, and diagnostic output configuration.

The scaling engine processes rules sequentially, with each rule specifying a target region, stream, emission variable, scaling factor, basis (mole or mass), and operation type (addition, multiplication, or overwrite). Rules can reference stream families to apply operations across multiple source categories simultaneously.

| Namelist Section | Purpose | Key Parameters |
|---|---|---|
| `Desid_Options` | Global DESID settings | `Desid_MaxLays` (emission layer cap) |
| `Desid_AreaNorm` | Area normalization | Stream label, area normalization toggle, projection adjustment |
| `Desid_SizeDist` | Aerosol mode mapping | Stream label, emission mode, reference mode |
| `Desid_RegionDef` | Region mask definitions | Region label, file label, variable name |
| `Desid_StreamFam` | Stream family groups | Family name, member stream labels |
| `Desid_Diag` | Diagnostic output | Stream list, format (3D/COLSUM/LAYER1), species list |
| `Desid_Rules` | Scaling instructions | Region, stream, variable, factor, basis, operation |

Sources: [CMAQ_Control_DESID.nml](CCTM/src/emis/emis/CMAQ_Control_DESID.nml#L1-L100), [desid_param_module.F](CCTM/src/emis/emis/desid_param_module.F#L30-L80), [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L30-L80)

## Time-Stepping and Diagnostic Output

The `DESID_DRIVER` subroutine orchestrates emission computation at each science time step, maintaining separate diagnostic and operational emission calculations. Diagnostic emissions are computed at output time steps (typically hourly) for consistent output timestamps, while operational emissions are computed at half-timestep offsets to align with the vertical diffusion operator's temporal discretization.

This dual-calculation pattern ensures that diagnostic output files contain emission values consistent with their reported timestamps, even though the emissions actually used by the model may be temporally offset by half a synchronization step.

```mermaid
sequenceDiagram
    participant Driver as SCIPROC
    participant DESID as DESID_DRIVER
    participant Diag as DESID_GET_EMIS (Diag)
    participant Oper as DESID_GET_EMIS (Oper)
    participant VDiff as VDIFF

    Driver->>DESID: DESID_DRIVER(JDATE, JTIME, TSTEP)
    
    Note over DESID,Diag: Check if output time step
    DESID->>Diag: DESID_GET_EMIS (L_DESID_DIAG=.TRUE.)
    Diag->>Diag: Compute emissions at output time
    Diag->>Diag: Write diagnostic files
    
    DESID->>Oper: DESID_GET_EMIS (L_DESID_DIAG=.FALSE.)
    Oper->>Oper: Compute emissions at JDATE, JTIME
    Oper->>VDiff: Return VDEMIS_DIFF
```

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L290-L378)

## Runtime Configuration

Inline emissions are activated through environment variables in the CMAQ run script. Each emission module has a corresponding toggle that controls whether the inline computation is performed or whether emissions are read from pre-processed files.

| Environment Variable | Module | Values | Effect |
|---|---|---|---|
| `CTM_BIOGEMIS` | BEIS/MEGAN | `BEIS`, `MEGAN`, `Y`, `N` | Enable inline biogenic emissions |
| `CTM_LTNG_EMISSIONS` | LTNG_DEFN | `Y`, `N` | Enable lightning NO |
| `LTNG_FNAME` | LTNG_DEFN | `INLINE`, filename | Lightning source type |
| `CTM_WB_DUST` | DUST_EMIS | `Y`, `N` | Enable wind-blown dust |
| `CTM_MARINE_EMISS` | MGEMIS | `Y`, `N` | Enable marine gas emissions |
| `CTM_SSEMIS` | SSEMIS | `Y`, `N` | Enable sea-spray aerosol |
| `CTM_PT3D_EMISS` | PT3D_DEFN | `Y`, `N` | Enable 3D point sources |

Sources: [BEIS_DEFN.F](CCTM/src/emis/emis/BEIS_DEFN.F#L30-L35), [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L130-L160), [DUST_EMIS.F](CCTM/src/emis/emis/DUST_EMIS.F#L130-L160)

## Data Flow Summary

All emission modules ultimately populate the `VDEMIS_DIFF` array, which maps emission rates to the set of diffused species in the model. This array is dimensioned by species, layer, column, and row, and serves as the input to the vertical diffusion operator. The DESID framework handles all unit conversions (moles to mass, seconds to hours), area normalization (multiplying fluxes by grid cell area), and projection adjustments (applying map scale factors for conformal grids) before emission rates reach the transport solver.

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L400-L500), [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L25-L30)

## Next Steps

For deeper exploration of specific emission types, continue to [Biogenic, Lightning, and Marine Emissions](29-biogenic-lightning-and-marine-emissions) for detailed algorithm descriptions, or [Emission Control and Scaling (DESID)](30-emission-control-and-scaling-desid) for comprehensive configuration guidance. The [CMAQ Modeling System Overview](9-cmaq-modeling-system-overview) provides broader context for how emissions integrate with the full simulation workflow.