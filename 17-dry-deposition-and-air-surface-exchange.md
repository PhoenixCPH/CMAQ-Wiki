Dry deposition and air-surface exchange represents the removal of atmospheric pollutants to terrestrial and aquatic surfaces, and for certain species, the bidirectional emission flux back to the atmosphere. This module operates at every chemistry-transport model (CTM) synchronization step, computing species-specific deposition velocities that are subsequently applied during vertical diffusion. CMAQ provides two independent schemes: **M3DRY** (Models-3 Dry Deposition) and **STAGE** (Surface Tiled Aerosol and Gaseous Exchange), each implementing the resistance-in-series framework with distinct architectural approaches to sub-grid heterogeneity.

Sources: [m3dry.F](CCTM/src/depv/m3dry/m3dry.F#L24-L31), [STAGE_MOD.F](CCTM/src/depv/stage/STAGE_MOD.F#L20-L41)

## Architectural Overview

The dry deposition module sits within the CCTM operator-splitting sequence, invoked during the vertical diffusion (VDIFF) stage. At each sync step, concentrations from layer one are extracted, deposition velocities are computed for all deposited species, and the resulting velocities plus any bidirectional production terms are returned to the vertical diffusion solver. Both M3DRY and STAGE share a common interface layer defined in `DEPV_DEFN.F`, which manages species mapping, array allocation, and I/O for diagnostic deposition files.

```mermaid
graph TD
    A[VDIFF Sync Step] --> B[DEPV_DEFN: GET_DEPV]
    B --> C[CGRID_DEPV: Extract Layer-1 Concentrations]
    C --> D{Scheme Selection}
    D -->|M3DRY| E[m3dry.F: Grid-Averaged Vd]
    D -->|STAGE| F[STAGE_MOD.F: GAS_X]
    E --> G[MOSAIC_MOD: Sub-grid Mosaic]
    F --> H[MOSAIC_MOD: Sub-grid Tiling]
    E --> I[AERO_DEPV: Aerosol Vd]
    F --> I
    G --> J[Return: DEPVEL_GAS, PLDV, NH3_DDEP]
    H --> J
    I --> J
    J --> K[VDIFF: Apply Vd to Vertical Transport]
```

Sources: [DEPV_DEFN.F](CCTM/src/depv/m3dry/DEPV_DEFN.F#L454-L544), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L20-L44)

The fundamental physics governing both schemes follows the resistance-in-series analogy to Ohm's law:

**Vd = 1 / (Ra + Rb + Rc)**

where **Ra** is the aerodynamic resistance (turbulent transport through the surface layer), **Rb** is the quasi-laminar boundary layer resistance (molecular diffusion through the viscous sublayer), and **Rc** is the bulk surface resistance encompassing stomatal, cuticular, soil, and snow pathways. The schemes diverge in how Rc is constructed and how sub-grid land use heterogeneity is resolved.

## M3DRY: Grid-Averaged Resistance Formulation

M3DRY computes a single grid-cell-averaged deposition velocity per species using aggregated meteorological and land-surface fields. The scheme processes land and water cells through distinct pathways, with canopy wetness (DELTA) determined either from explicit precipitation data or approximated from dew formation criteria using the Wesely algorithm.

Sources: [m3dry.F](CCTM/src/depv/m3dry/m3dry.F#L404-L475)

### Resistance Network for Land Surfaces

The surface resistance Rc for land cells combines parallel pathways through vegetation and bare ground, weighted by the vegetation fraction:

```
Rc⁻¹ = veg × (Rstom⁻¹ + (1-Δ)×LAI×Rcut⁻¹ + Δ×LAI×Rwet⁻¹ + Rgndc⁻¹)
     + (1-veg) × ((1-Δ)×Rgnd⁻¹ + Δ×Rgw⁻¹)    [non-snow]
     + (1-veg) × ((1-xm)×Rsnow⁻¹ + xm×(Rsndiff+Rgw)⁻¹)    [snow]
```

Here, **Rstom** combines bulk stomatal resistance with mesophyll resistance parameterized as a function of Henry's law solubility following Wesely (1989). The **Rcut** dry cuticle resistance scales with species-specific reactivity (AR), while **Rgndc** represents the composite resistance through the canopy to the ground, incorporating the in-canopy transfer resistance (RINC). Snow coverage introduces a liquid water mass fraction (xm) that partitions between dry snow resistance and wet-ground pathways.

Sources: [m3dry.F](CCTM/src/depv/m3dry/m3dry.F#L660-L677)

### Water Surface Exchange

Over water bodies, the surface resistance simplifies to the quasi-laminar water resistance (Rgw), which depends on the effective Henry's law constant, the Schmidt-to-Prandtl number ratio, and the friction velocity scaled by d3 (1.386×10⁻²). For ozone over ocean waters, an iodide-mediated chemical enhancement following Chang et al. (2004) increases the effective deposition velocity by computing an additional reaction term proportional to estimated iodide concentration.

Sources: [m3dry.F](CCTM/src/depv/m3dry/m3dry.F#L516-L575)

### Bidirectional Ammonia Flux (ABFLUX)

When the ABFLUX option is enabled, M3DRY invokes the `ABFLUX_MOD.F` module to compute bidirectional NH₃ exchange. The model tracks soil ammonium concentrations from EPIC (Environmental Policy Integrated Climate) and computes compensation points at the stomatal and ground levels. The net flux is the difference between emission and deposition, with the deposition velocity adjusted to reflect the gradient between atmospheric concentration and the compensation point concentration. Heterogeneous HONO production from NO₂ on ground and building surfaces is also computed as a pseudo-first-order reaction proportional to leaf area and urban fraction.

Sources: [m3dry.F](CCTM/src/depv/m3dry/m3dry.F#L689-L704), [ABFLUX_MOD.F](CCTM/src/depv/m3dry/ABFLUX_MOD.F#L21-L24)

## STAGE: Sub-Grid Tiled Exchange

STAGE resolves dry deposition at the sub-grid land use category level, computing separate deposition velocities for each tiled land use fraction within a grid cell. This approach applies the Nemitz et al. (2001) two-layer canopy model, treating all gaseous species as potentially bidirectional with compensation points at the leaf stomata, leaf surface, and soil. The scheme outputs area-weighted grid-mean velocities while preserving the ability to diagnose land-use-specific fluxes.

Sources: [STAGE_MOD.F](CCTM/src/depv/stage/STAGE_MOD.F#L22-L41), [MOSAIC_MOD.F](CCTM/src/depv/stage/MOSAIC_MOD.F#L63-L96)

### Tiled Resistance Architecture

The STAGE GAS_X subroutine iterates over land use tiles, computing resistances independently for each tile before aggregating to the grid mean. The key structural difference from M3DRY is that Ra, Rb, and Rc are computed per-tile using tile-specific meteorology (USTAR, LAI, VEG, DELTA) from the MOSAIC data structure:

```mermaid
graph LR
    A[Grid Cell] --> B[Tile 1: Forest]
    A --> C[Tile 2: Agriculture]
    A --> D[Tile 3: Water]
    A --> E[Tile N: Urban]
    B --> F[Ra₁ + Rb₁ + Rc₁ → Vd₁]
    C --> G[Ra₂ + Rb₂ + Rc₂ → Vd₂]
    D --> H[Ra₃ + Rb₃ + Rwat₃ → Vd₃]
    E --> I[RaN + RbN + RcN → VdN]
    F --> J[Vd_grid = Σ frac_lu × Vd_lu]
    G --> J
    H --> J
    I --> J
```

Sources: [STAGE_MOD.F](CCTM/src/depv/stage/STAGE_MOD.F#L458-L621)

### Compensation Point Network

STAGE computes concentrations at four key nodes in the resistance network using Kirchhoff's current law, following the Nemitz et al. (2001) formulation:

| Node | Symbol | Physical Meaning |
|------|--------|-----------------|
| Atmospheric | c_atm | Ambient concentration at measurement height |
| Canopy (z₀) | c_z0 | Concentration at canopy roughness height |
| Leaf interior | c_leaf | Concentration at leaf surface (compensation point) |
| Stomatal | c_stom | Concentration in leaf apoplast |
| Cuticular | c_cut | Concentration at wet/dry cuticle surface |
| Under-canopy soil | c_ll | Concentration in soil air space beneath canopy |
| Bare soil | c_grnd | Concentration in soil air space (no canopy) |
| Surface water | c_wat | Concentration in surface water film |

The leaf compensation point c_leaf is computed as the weighted sum of all concentration sources divided by the sum of all conductance products, then c_z0 is derived from c_leaf and the under-canopy concentration. The deposition velocity follows from the flux-concentration relationship.

Sources: [STAGE_MOD.F](CCTM/src/depv/stage/STAGE_MOD.F#L567-L612)

### Resistance Functions

STAGE delegates resistance calculations to pure functions in `STAGE_FUNCTIONS.F`, providing a modular interface for each resistance component:

| Function | Resistance Type | Key Dependencies |
|----------|----------------|-----------------|
| `Calc_Rbw` | Quasi-laminar boundary layer | ustar, Schmidt/Prandtl ratio |
| `Calc_Rwater` | Surface water | ustar, Henry's constant, iodide (O₃), sea ice |
| `Calc_Rb_leaf` | Leaf quasi-laminar | kinematic viscosity, diffusivity, leaf width, LAI |
| `Calc_Rst` | Stomatal | minimum stomatal resistance, diffusivity ratio, Henry's constant, f₀, LAI |
| `Calc_Rcut` | Cuticular | temperature, reactivity, molar volume, mass accommodation, RH, snow state |
| `Calc_Rg` | Soil/ground | diffusivity, reactivity, soil moisture profile, irrigation fraction, snow state |
| `Calc_ldry` | Dry soil diffusion length | volumetric soil moisture at 1cm and 5cm, saturation point |

Sources: [STAGE_FUNCTIONS.F](CCTM/src/depv/stage/STAGE_FUNCTIONS.F#L33-L98)

### Aerosol Deposition Options

STAGE provides three mutually exclusive aerosol deposition schemes selected via environment variables:

| Option | Variable | Description |
|--------|----------|-------------|
| Pleim et al. 2022 | `CTM_STAGE_P22` | New mechanistic model with improved accumulation mode deposition in forested areas |
| Emerson et al. 2020 | `CTM_STAGE_E20` | CSU model capturing observed Vd minimum at ~0.1 μm (default) |
| CMAQ v5.3 legacy | `CTM_STAGE_S22` | Original Binkowski and Shankar (1995) parameterization |

Sources: [STAGE_MOD.F](CCTM/src/depv/stage/STAGE_MOD.F#L129-L141), [Release Notes](DOCS/Release_Notes/CMAQ-Release-Notes:-Dry-Deposition-Air-Surface-Exchange:-Surface-Tiled-Aerosol-and-Gaseous-Exchange-(STAGE).md#L52-L75)

### Configuration via Namelist

STAGE exposes extensive configurability through `CMAQ_Control_STAGE.nml`, which defines the master deposition species table with parameters including relative reactivity, Wesely f₀ factor, molar volume (LeBas), and mass accommodation coefficient. Land use parameters (RSMIN, Z00, VEG0, LAI0, NH₃ emission potentials, leaf width, building area index) are also set via this namelist, eliminating the need to recompile for parameter adjustments.

Sources: [CMAQ_Control_STAGE.nml](CCTM/src/depv/stage/CMAQ_Control_STAGE.nml#L1-L30)

## Scheme Comparison

| Dimension | M3DRY | STAGE |
|-----------|-------|-------|
| **Spatial resolution** | Grid-cell averaged | Sub-grid land use tiles |
| **Bidirectional gases** | NH₃ (ABFLUX), Hg (HGBIDI) | All gases (Nemitz framework); NH₃, Hg special handling |
| **Canopy model** | Single-layer bulk resistance | Two-layer (Nemitz et al. 2001) |
| **Canopy wetness** | Approximated or from met model | Tile-specific from MOSAIC |
| **Aerosol deposition** | Pleim et al. 2022 or legacy | Three options (P22, E20, S22) |
| **Runtime configuration** | Compile-time species list | Namelist-driven (CMAQ_Control_STAGE.nml) |
| **Diagnostic output** | Grid-mean Vd per species | Grid-mean + per-tile Vd, LAI, Ra, Ustar, Z0 |
| **HONO production** | Heterogeneous surface reaction | Heterogeneous surface reaction |
| **O₃ ocean enhancement** | Chang et al. (2004) iodide | Same via Calc_Rwater |
| **Land use systems** | USGS-24, NLCD-40/50, MODIS-20 | Customizable mapping via namelist |

Sources: [m3dry.F](CCTM/src/depv/m3dry/m3dry.F#L24-L150), [STAGE_MOD.F](CCTM/src/depv/stage/STAGE_MOD.F#L20-L44), [LSM_MOD.F (STAGE)](CCTM/src/depv/stage/LSM_MOD.F#L52-L60)

## Integration with the CTM Solver

Dry deposition is invoked within the vertical diffusion operator at each CTM synchronization step. The sequence is:

1. **DEPV_INIT** allocates deposition velocity arrays and builds species mapping tables during model initialization.
2. **GET_DEPV** extracts layer-one concentrations, dispatches to the selected scheme (M3DRY or STAGE), and populates the `DEPV` and `PLDV` arrays.
3. The vertical diffusion solver applies Vd as a first-order loss boundary condition at the lowest model layer.
4. Bidirectional production terms (PLDV) are added as source terms for species with net emission fluxes.

For M3DRY, the call chain is `DEPV_DEFN → CGRID_DEPV → M3DRY → AERO_DEPV`. For STAGE, it is `DEPV_DEFN → CGRID_DEPV → GAS_X (per species, per tile) → AERO_DEPV`. Both schemes return deposition velocities in m/s and production terms in ppm·m/s.

Sources: [DEPV_DEFN.F](CCTM/src/depv/m3dry/DEPV_DEFN.F#L128-L450), [DEPV_DEFN.F](CCTM/src/depv/m3dry/DEPV_DEFN.F#L454-L654)

## Key Physical Parameters

The following parameters govern deposition behavior and are defined in the shared data module `ASX_DATA_MOD`:

| Parameter | Symbol | Typical Value | Role |
|-----------|--------|---------------|------|
| Reference cuticle resistance | rcw0 | 2000 s/m | Base wet cuticle resistance |
| Reference ground resistance | rg0 | 200 s/m | Base dry ground resistance |
| Wet ground resistance | rgwet0 | 200 s/m | Resistance over wet soil |
| Snow resistance scaling | rsnow0 | 1000 s/m | Base dry snow resistance |
| Snow diffusion resistance | rsndiff | 50 s/m | Resistance through wet snow |
| Friction velocity scaling (water) | d3 | 1.386×10⁻² | Relates atmospheric to water-side ustar |
| Prandtl number | Pr | 0.72 | Momentum-to-heat diffusivity ratio |
| Kinematic viscosity of air | kvis | 0.17 cm²/s | At 273.15 K |

Sources: [DEPVVARS.F](CCTM/src/depv/m3dry/DEPVVARS.F#L1-L50), [STAGE_FUNCTIONS.F](CCTM/src/depv/stage/STAGE_FUNCTIONS.F#L27-L28)

## Extending the Deposition Species List

Adding a new deposited species requires:

1. **M3DRY**: Update `DEPVVARS.F` with species name, diffusivity (DIF0), reactivity (AR), mesophyll factor (MESO), and LeBas molar volume (LEBAS). Update the species mapping in `DEPV_DEFN.F`.
2. **STAGE**: Add an entry to `CMAQ_Control_STAGE.nml` in the `STAGE_CHEM_DATA` array with species name, relative reactivity, f₀, molar volume, and mass accommodation coefficient. No recompilation required.
3. Both: Ensure the species appears in the DRYDEP SURR column of the GC, NR, or TR namelist with the matching species name and deposition velocity factor (VD_{SPC_NAME}).

Sources: [CMAQ_Control_STAGE.nml](CCTM/src/depv/stage/CMAQ_Control_STAGE.nml#L1-L30), [DEPV_DEFN.F](CCTM/src/depv/m3dry/DEPV_DEFN.F#L278-L349)

## Next Steps

- [Aerosol Dynamics and Thermodynamics](14-aerosol-dynamics-and-thermodynamics) — understand aerosol microphysics that interact with deposition removal
- [Atmospheric Transport (Advection and Diffusion)](16-atmospheric-transport-advection-and-diffusion) — examine how deposition couples with vertical diffusion
- [WRF-CMAQ Two-Way Coupling](26-wrf-cmaq-two-way-coupling) — explore how STAGE exchanges surface fluxes with the meteorological model
- [Cloud Processes and Aqueous Chemistry](15-cloud-processes-and-aqueous-chemistry) — contrast dry deposition with wet deposition mechanisms