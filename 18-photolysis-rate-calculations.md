Photolysis rate calculations form the radiative transfer backbone of CMAQ's gas-phase chemistry solver. At each time step, CMAQ computes wavelength-dependent photodissociation rate coefficients (J-values) for every grid cell by solving the radiative transfer equation through a vertically resolved atmosphere that contains gases, aerosols, and clouds. The system operates through two mutually exclusive modes: the **inline method**, which performs a full radiative transfer calculation at runtime using the Delta-Eddington two-stream approximation, and the **table method**, which interpolates pre-computed J-values from a lookup table indexed by solar zenith angle, altitude, and latitude. The inline method is the default and recommended approach for modern CMAQ applications because it dynamically responds to evolving aerosol optical properties, three-dimensional cloud fields, and surface albedo conditions.

Sources: [phot.F](CCTM/src/phot/inline/phot.F#L1-L80), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L1-L80), [phot.F (table)](CCTM/src/phot/table/phot.F#L1-L60)

## Architectural Overview

The photolysis module sits between the meteorological preprocessor (MCIP) and the gas-phase chemistry solver. Its primary function is to convert spectral actinic flux into photodissociation rate coefficients for each photochemical reaction listed in the mechanism's `PHOTAB` array.

```mermaid
graph TB
    subgraph "Preprocessing"
        MCIP["MCIP<br/>Met/Cro3D Files"]
        ICON["ICON<br/>Initial Conditions"]
        PREPROC["inline_phot_preproc<br/>CSQY + Optics Tables"]
    end

    subgraph "CCTM Photolysis Module"
        PHOT["PHOT() Entry Point"]
        MET_DATA["PHOT_MET_DATA<br/>Solar Geometry & Met Fields"]
        ALBEDO["PHOTOLYSIS_ALBEDO<br/>Surface Reflectivity"]
        CSQY["CSQY_DATA<br/>Cross-sections & Quantum Yields"]
        AERO["AERO_PHOTDATA<br/>Aerosol Optical Properties"]
        CLOUD["CLOUD_OPTICS<br/>Hydrometeor Optics"]
        RAD["NEW_OPTICS → TWOSTREAM_S<br/>Delta-Eddington Solver"]
    end

    subgraph "Output"
        RJ["RJ(:,:,:,:)<br/>J-values (min⁻¹)"]
        DIAG["PHOTDIAG Files<br/>Optical Depths, Irradiance"]
    end

    MCIP --> MET_DATA
    ICON --> CSQY
    PREPROC --> CSQY
    PREPROC --> AERO

    PHOT --> MET_DATA
    PHOT --> ALBEDO
    PHOT --> CSQY
    PHOT --> AERO
    PHOT --> CLOUD

    MET_DATA --> RAD
    ALBEDO --> RAD
    CSQY --> RAD
    AERO --> RAD
    CLOUD --> RAD

    RAD --> RJ
    RAD --> DIAG
    RJ --> GAS["Gas-Phase Chemistry Solver"]
```

Sources: [phot.F](CCTM/src/phot/inline/phot.F#L400-L450), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L180-L220), [PHOTOLYSIS_ALBEDO.F](CCTM/src/phot/inline/PHOTOLYSIS_ALBEDO.F#L1-L50)

## Dual-Mode Architecture: Inline vs. Table

CMAQ supports two fundamentally different computational strategies for photolysis rate calculation, selected at compile time.

| Dimension | Inline Method | Table Method |
|-----------|--------------|--------------|
| **Source directory** | `CCTM/src/phot/inline/` | `CCTM/src/phot/table/` |
| **Core algorithm** | Delta-Eddington two-stream radiative transfer per grid cell | 4D linear interpolation (time × latitude × altitude × reaction) |
| **Input data files** | `CSQY_DATA_<mech>`, `PHOT_OPTICS.dat` | `XJ_DATA` (precomputed J-value table) |
| **Cloud treatment** | 3D resolved clouds + subgrid ACM clouds with hydrometeor optics | 1D cloud attenuation correction (liquid water path) |
| **Aerosol feedback** | Full spectral aerosol extinction/scattering from modal composition | None (fixed aerosol assumptions baked into table) |
| **Surface albedo** | Dynamic, land-use-dependent, seasonally and zenith-angle corrected | None |
| **Computational cost** | Higher (~15-25% of chemistry timestep) | Lower (lookup + interpolation only) |
| **Accuracy** | Physically consistent with instantaneous atmospheric state | Approximate; degrades for non-standard domains |
| **Diagnostic output** | PHOTDIAG1/2/3 with per-wavelength optical depths | PHOTDIAG1 with basic J-values and column densities |

The inline method's `NEW_OPTICS` subroutine ([PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L200-L250)) solves the radiative transfer equation independently for each grid column, while the table method's `PHOT` subroutine ([phot.F (table)](CCTM/src/phot/table/phot.F#L400-L500)) performs multi-dimensional interpolation over precomputed values. The table method remains supported for legacy applications and hemispheric simulations where computational cost dominates, but the inline method is required for studies involving aerosol radiative effects, complex cloud fields, or non-standard land-use classifications.

Sources: [phot.F (table)](CCTM/src/phot/table/phot.F#L1-L60), [PHOT_MOD.F (table)](CCTM/src/phot/table/PHOT_MOD.F#L1-L80)

## Radiative Transfer Engine: The Delta-Eddington Two-Stream Solver

The core of the inline method is the `TWOSTREAM_S` subroutine, which implements the Delta-Eddington approximation described by Joseph et al. (1976) and Toon et al. (1989). The solver operates on a per-wavelength basis across 7 (default) or 11 (MPAS-CMAQ) spectral bands spanning 177.5–850 nm.

The computational sequence within `NEW_OPTICS` follows a deterministic pipeline:

```mermaid
flowchart TD
    A["Entry: NEW_OPTICS"] --> B["Compute slant paths<br/>SLANTPATH2: spherical geometry"]
    B --> C["Load gas cross-sections<br/>CSZ and QYZ arrays"]
    C --> D["Loop over wavelengths IWL=1..NWL"]
    
    D --> E["Compute Rayleigh scattering<br/>GETSRAY: molecular cross-sections"]
    E --> F["Compute gas extinction<br/>O3 + NO2 absorption per layer"]
    F --> G["Compute aerosol optics<br/>AERO_PHOTDATA: extinction, SSA, g"]
    G --> H["Compute cloud optics<br/>CLOUD_OPTICS: liquid/ice/aggregate"]
    H --> I["Assemble layer optical properties<br/>DTAU, OM, G arrays"]
    I --> J["Delta-Eddington scaling<br/>Forward peak removal"]
    J --> K["Solve two-stream system<br/>TWOSTREAM_S: tridiagonal matrix"]
    K --> L["Compute actinic flux<br/>FSUM = FDIR + FDN + FUP"]
    L --> M["Compute J-values<br/>J = Σ actinic_flux × CS × QY"]
    
    M --> N{More wavelengths?}
    N -->|Yes| D
    N -->|No| O["Convert units: s⁻¹ → min⁻¹"]
    O --> P["Return BLKRJ to PHOT"]
```

At each wavelength, the total optical depth is decomposed into molecular (Rayleigh), gas absorption (O₃, NO₂), aerosol extinction, and cloud scattering components. The slant path calculation (`SLANTPATH2`) uses the spherical geometry formulation of Dahlback and Stamnes (1991), which correctly handles solar zenith angles approaching 90° by computing the Chapman function along curved ray paths through the atmosphere.

The Delta-Eddington scaling step removes the strong forward-scattering peak from aerosol and cloud phase functions by redistributing a fraction of the scattered energy into the direct beam. This transformation modifies the optical depth τ, single-scattering albedo ω, and asymmetry factor g:

- τ' = (1 − ω·g²)·τ
- ω' = (1 − g²)·ω / (1 − ω·g²)
- g' = (g − g²) / (1 − g²)

The scaled parameters feed into the tridiagonal system solved by `TWOSTREAM_S`, which computes upward and downward diffuse fluxes alongside the attenuated direct beam at every model layer boundary.

Sources: [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L850-L900), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L1450-L1520), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L1200-L1280)

## Cross-Section and Quantum Yield Data Pipeline

Photolysis rates are computed as the spectral integral of actinic flux multiplied by the molecular absorption cross-section σ(λ) and quantum yield φ(λ):

J = ∫ F(λ) · σ(λ,T,P) · φ(λ,T,P) dλ

The `CSQY_DATA` module manages this data through a two-stage reference-to-mechanism mapping system. The reference dataset (`CSQY_DATA_<mech>`) contains cross-sections and quantum yields at multiple temperatures across the model's wavelength bins. During initialization, `LOAD_CSQY_DATA` reads the reference file and constructs a mapping from the mechanism's `PHOTAB` reaction names to the reference data indices.

| Data Dimension | Inline Method | Preprocessing Source |
|---------------|--------------|---------------------|
| **Wavelength bins** | 7 default (177.5–850 nm) | `wavel-bins.dat` |
| **Temperature levels** | Typically 3–5 levels | Computed during preprocessing |
| **Cross-sections** | σ(λ, T, P) in cm² | Individual files in `photolysis_CSQY_data/` |
| **Quantum yields** | φ(λ, T, P), dimensionless | Same files as cross-sections |
| **Solar flux** | F(λ) in photons·cm⁻²·s⁻¹ | `solar-p05nm-UCI.dat` |

The `inline_phot_preproc` utility ([UTIL/inline_phot_preproc/](UTIL/inline_phot_preproc/)) processes raw high-resolution cross-section and quantum yield data into the condensed wavelength bin structure. This preprocessing follows the FAST-JX methodology: first allocating data to wavelength intervals, then averaging over bins weighted by the UCI solar spectrum. The utility requires the mechanism's `RXNS_DATA_MODULE.F90` (produced by `chemmech`) to identify which photolysis reactions are active, then reads the corresponding data files from `photolysis_CSQY_data/` (over 200 species-specific files) and produces the `CSQY_DATA_<mech>` output.

Special density-dependent corrections are applied to certain species (acetaldehyde, methyl glyoxal, formaldehyde) using quenching coefficient formulations. These corrections are parameterized in the `CSQY_ADJUSTMENTS` array ([CSQY_DATA.F](CCTM/src/phot/inline/CSQY_DATA.F#L180-L200)) and account for collisional deactivation effects that vary with atmospheric pressure.

Sources: [CSQY_DATA.F](CCTM/src/phot/inline/CSQY_DATA.F#L200-L280), [README.md](UTIL/inline_phot_preproc/README.md#L1-L80), [CSQY_DATA.F](CCTM/src/phot/inline/CSQY_DATA.F#L180-L200)

## Aerosol Optical Properties Module

The `AERO_PHOTDATA` module computes wavelength-dependent aerosol optical properties from the modal aerosol composition tracked by CMAQ's aerosol dynamics module. Three computational methods are available:

| Method | Description | Cost | Accuracy |
|--------|-------------|------|----------|
| **FastOptics** | Pre-tabulated Mie results interpolated by size parameter | Lowest | Good for typical conditions |
| **Fast Mie (WRF)** | On-the-fly Mie calculation using modal parameters | Medium | Matches Mie theory for spheres |
| **Full Mie** | Complete Mie scattering solution | Highest | Reference solution |

The module tracks aerosol optical properties for each mode (typically Aitken, accumulation, and coarse) across all wavelength bins. For each layer and wavelength, it computes:
- Extinction coefficient (β_ext) in m⁻¹
- Scattering coefficient (β_scat) in m⁻¹
- Absorption coefficient (β_abs) in m⁻¹
- Asymmetry factor (g), dimensionless

Refractive indices are loaded from species-specific data files covering water, dust, soot, sea salt, sulfate, nitrate, organic carbon, and secondary organic aerosol (SOA) from various precursors (isoprene, α-pinene, limonene, toluene, xylenes, naphthalene). The complex refractive index m = n − ik is interpolated to the model's wavelength bins during preprocessing.

Angström interpolation is used to estimate aerosol optical depth at 550 nm when diagnostic output is enabled, using the wavelength dependence between the two bins bracketing 550 nm.

Sources: [AERO_PHOTDATA.F](CCTM/src/phot/inline/AERO_PHOTDATA.F#L1-L80), [AERO_PHOTDATA.F](CCTM/src/phot/inline/AERO_PHOTDATA.F#L80-L150)

## Cloud Radiative Effects

CMAQ's inline photolysis accounts for both resolved (grid-scale) and subgrid (convective) cloud effects through the `CLOUD_OPTICS` module. Five hydrometeor types are treated:

| Hydrometeor | Phase | Optical Treatment |
|-------------|-------|-------------------|
| Cloud liquid droplets | Liquid | Hu & Stamnes (1993) parameterization, 10 μm effective radius |
| Ice particles | Ice | Fu (1996) parameterization with generalized effective size |
| Snow | Ice aggregate | Lumped into aggregate category |
| Graupel | Ice aggregate | Lumped into aggregate category |
| Rain | Liquid | Lumped into aggregate category |

For resolved clouds, the optical properties are computed from the hydrometeor water/ice content (QC, QI, QR, QS, QG) passed from the meteorological fields. The cloud extinction coefficient is proportional to the liquid/ice water content, with the proportionality factor (β/LWC) derived from Mie calculations. The single-scattering albedo for water clouds is effectively unity (ω ≈ 0.9999), while ice particles have wavelength-dependent coalbedo values from the Fu parameterization tables.

The cloud layering correction factor accounts for the overlap assumption: when clouds occupy multiple layers, the effective optical depth is reduced compared to a single-layer cloud with the same total water content. This correction is controlled by the `CLOUD_LAYERING` flag and applies the maximum-random overlap assumption.

For subgrid clouds (ACM cloud scheme), the photolysis calculation is performed twice: once for the clear/resolved sky, then again with subgrid cloud properties replacing the lower atmospheric layers. The final J-values are cloud-fraction-weighted averages:

J_final = (1 − f_cloud) · J_clear + f_cloud · J_cloudy

Sources: [CLOUD_OPTICS.F](CCTM/src/phot/inline/CLOUD_OPTICS.F#L1-L80), [phot.F](CCTM/src/phot/inline/phot.F#L1000-L1100), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L700-L750)

## Surface Albedo Model

The `PHOTOLYSIS_ALBEDO` module computes spectrally dependent surface albedo as a function of land-use category, solar zenith angle, season, and snow/ice cover. The model supports four land-use classification schemes (NLCD50, NLCD40, USGS, MODIS) with automatic mapping to the reference albedo database.

For each wavelength bin, the surface albedo is computed as:

α_surface = α_base · f_seasonal · f_zenith + f_snow · α_snow

where the seasonal correction accounts for vegetation phenology, the zenith-angle correction accounts for the Fresnel reflectance dependence on solar angle (particularly important over water), and the snow correction boosts albedo for snow-covered surfaces. Water surfaces use a separate formulation based on solar zenith angle and a small seasonal variation.

Sea ice is treated as a distinct surface type with its own albedo parameters, activated when surface temperature falls below the freezing threshold (271.36 K).

Sources: [PHOTOLYSIS_ALBEDO.F](CCTM/src/phot/inline/PHOTOLYSIS_ALBEDO.F#L1-L100), [PHOTOLYSIS_ALBEDO.F](CCTM/src/phot/inline/PHOTOLYSIS_ALBEDO.F#L200-L300)

## Stratospheric Ozone Column Constraint

The inline photolysis module constrains the modeled tropospheric ozone column using satellite observations from the Ozone Monitoring Instrument (OMI). The `O3TOTCOL` subroutine reads a climatological OMI dataset (`OMI_1979_to_2019.dat`) to obtain the total column ozone for each grid cell's location and date.

When the modeled tropospheric ozone column exceeds the climatological total minus a minimum stratospheric reserve (typically 55% of the total column for a domain top at 50 hPa), the stratospheric ozone optical depth is adjusted downward to prevent unphysical negative optical depths above the model top. The `SEAS_STRAT_O3_MIN` module provides the minimum stratospheric ozone fraction as a function of season and domain top pressure.

This constraint is critical for maintaining physically consistent radiative transfer solutions, particularly for simulations with elevated ozone concentrations or domains with low model tops.

Sources: [o3totcol.f](CCTM/src/phot/inline/o3totcol.f#L1-L80), [SEAS_STRAT_O3_MIN.F](CCTM/src/phot/inline/SEAS_STRAT_O3_MIN.F#L1-L50), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L40-L60)

## Diagnostic Output

When `PHOTDIAG` is enabled, the photolysis module produces three diagnostic output files:

| File | Content | Variables |
|------|---------|-----------|
| **PHOTDIAG1** | 2D (surface-level) diagnostics | COSZENS, OZONE_COLUMN, NO2_COLUMN, CO_COLUMN, HCHO_COLUMN, SO2_COLUMN, TROPO_O3_COLUMN, JNO2, JO3O1D, RESOLVED_CFRAC, TRANS_DIFFUSE, TRANS_DIRECT, REFLECT_COEFF |
| **PHOTDIAG2** | 3D optical properties per selected wavelength | AERO_EXT, AERO_SCAT, AERO_ASYM, GAS_EXT, TOT_EXT, ACTINIC_FX, TAU_AERO, TAU_ABS_AERO, TAU_CLOUD, TAU_TOT |
| **PHOTDIAG3** | 3D optical depths per selected wavelength | TAUO3_TOP, TAU_AERO, TAU_ABS_AERO, TAU_CLOUD, TAU_TOT, SSA_CLOUD, ASY_CLOUD |

The wavelengths output to PHOTDIAG2 and PHOTDIAG3 are controlled by the `NWAVE_PHOTDIAG` environment variable, which accepts a list of wavelength bin names (e.g., "333 381 607" for three bins centered at those wavelengths). The `NLAYS_PHOTDIAG` variable controls the number of vertical layers output (default: all layers).

Additional aerosol metrics at 550 nm (AOD and extinction) are passed to the ELMO (Emission, Layered, and Meteorology Output) diagnostic module for PM process analysis.

Sources: [opphot.F](CCTM/src/phot/inline/opphot.F#L50-L150), [phot.F](CCTM/src/phot/inline/phot.F#L450-L550)

## Execution Flow and Integration with Chemistry

The photolysis module is invoked once per chemistry timestep from the CCTM driver. The main execution sequence is:

1. **Initialization** (first call only): Load CSQY data, optics data, initialize aerosol and cloud optics modules, initialize surface albedo model, allocate diagnostic arrays, open diagnostic files via `OPPHOT`.

2. **Darkness check**: Compute cosine of solar zenith angle for each grid cell. Cells with COSZEN ≤ 0 (sun below horizon) receive zero J-values and skip the radiative transfer calculation.

3. **Column loop**: For each non-dark grid cell:
   - Extract vertical profiles of temperature, pressure, density, O₃, and NO₂ from the concentration array
   - Compute total ozone column from OMI climatology
   - Determine cloud layer flags and hydrometeor contents
   - Compute aerosol optical properties from modal composition
   - Compute surface albedo for all wavelength bins
   - Call `NEW_OPTICS` for resolved-sky J-values
   - If ACM clouds exist, call `NEW_OPTICS` again for cloudy-sky J-values
   - Combine J-values using cloud-fraction weighting
   - Convert units from s⁻¹ to min⁻¹ for the chemistry solver

4. **Diagnostic write**: When the output interval is reached, write PHOTDIAG files.

The computed J-values are stored in the `RJ(NCOLS, NROWS, NLAYS, NPHOTAB)` array and passed to the gas-phase chemistry solver ([Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers)), where they enter the chemical ordinary differential equation system as first-order rate constants for photodissociation reactions.

Sources: [phot.F](CCTM/src/phot/inline/phot.F#L800-L850), [phot.F](CCTM/src/phot/inline/phot.F#L1100-L1200), [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L150-L180)

## Performance Considerations

The inline photolysis calculation typically consumes 15–25% of the total chemistry timestep on standard domains. The dominant cost is the wavelength loop within `NEW_OPTICS`, where each wavelength requires:
- Layer-by-layer optical depth assembly (O(NLAYS))
- Tridiagonal matrix solution in `TWOSTREAM_S` (O(NLAYS))
- Actinic flux to J-value conversion (O(NLAYS × NPHOTAB))

Several optimization strategies are available:

| Strategy | Implementation | Speedup |
|----------|---------------|---------|
| **Reduce wavelength bins** | Set `N_WAVEBANDS_OUT` during preprocessing | 2–3× (7→3 bins) |
| **Cache repeated profiles** | `NEW_PROFILE` flag skips recomputation when met fields unchanged | 1.2–1.5× for steady met |
| **Skip subgrid clouds** | Disable ACM cloud option | 1.1–1.3× for low cloud fraction |
| **FastOptics mode** | Use pre-tabulated aerosol optics | 1.2× vs. Fast Mie |
| **Coarse diagnostic output** | Reduce `NLAYS_PHOTDIAG` and `NWAVE_PHOTDIAG` | 1.1× I/O reduction |

For MPAS-CMAQ global simulations, 11 wavelength bands are used to capture the broader spectral range required for stratospheric chemistry, increasing the radiative transfer cost proportionally.

Sources: [PHOT_MOD.F](CCTM/src/phot/inline/PHOT_MOD.F#L850-L900), [README.md](UTIL/inline_phot_preproc/README.md#L150-L180)

## Key References

- **Toon, O.B. et al. (1989)**: Rapid calculation of radiative heating rates and photodissociation rates in inhomogeneous multiple scattering atmospheres, *J. Geophys. Res.*, 94(D13), 16287–16301. [Delta-Eddington solver foundation]
- **Joseph, J.H. et al. (1976)**: The delta-Eddington Approximation for radiative flux transfer, *J. Atmos. Sci.*, 33(12), 2452–2459. [Scaling method]
- **Dahlback, A. & Stamnes, K. (1991)**: A new spherical model for computing the radiation field available for photolysis and heating at twilight, *Planetary and Space Sciences*, 39(5), 671–683. [Slant path geometry]
- **Hu, Y.X. & Stamnes, K. (1993)**: An accurate parameterization of the radiative properties of water clouds suitable for use in climate models, *J. Climate*, 6, 728–742. [Cloud optics]
- **Fast, J.D. et al.**: Evolution of ozone, particulates, and aerosol direct radiative forcing using a fully coupled meteorology-chemistry-aerosol model. [Aerosol optics methodology]