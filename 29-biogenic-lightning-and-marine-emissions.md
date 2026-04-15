This page documents CMAQ's inline natural emission modules — biogenic VOCs from vegetation, nitrogen oxides from lightning, and gas-phase plus aerosol emissions from marine environments. These modules operate within the CCTM chemistry-transport model and are orchestrated through the DESID (Detailed Emissions Scaling, Isolation, and Diagnostics) framework, allowing them to run simultaneously with anthropogenic emission streams and be selectively controlled via emission control namelists.

Unlike pre-processed gridded emissions, these natural sources are computed dynamically at each model time step using meteorological drivers (temperature, radiation, wind speed, precipitation) and land-cover/land-use data. This approach captures diurnal and synoptic variability that static emission inventories cannot represent.

## Architectural Overview

The three emission categories form a parallel processing pipeline within the CCTM time-stepping loop. Each module follows a consistent initialization → computation → unit conversion pattern, with emissions routed through DESID before being injected into the vertical diffusion operator.

```mermaid
flowchart TD
    A["CCTM Time Step Loop"] --> B{"DESID Module\n[desid_module.F]"}
    
    B --> C["CASE 4: BEIS Biogenic"]
    B --> D["CASE 9: MEGAN Biogenic"]
    B --> E["CASE 6: Lightning NO"]
    B --> F["CASE 5: Marine Gas"]
    B --> G["CASE 7: Sea Spray Aerosol"]
    
    C --> H["beis.F\nTemperature + PAR → ISOP, MBO, OVOC"]
    D --> I["MEGAN_DEFN.F\nCanopy model → 19 emission classes + Soil NO"]
    E --> J["LTNG_DEFN.F\nConvective precip / NLDN → NO vertical profile"]
    F --> K["MGEMIS.F\nWind + SST → DMS, halocarbons, HOI/I2"]
    G --> L["SSEMIS.F\nWind speed → Sea salt size distribution"]
    
    H --> M["VDEMIS_BI\nmol/s"]
    I --> N["VDEMIS_ME\nmol/s"]
    J --> O["VDEMIS_LT\nmol/s, 3D"]
    K --> P["VDEMIS_MG\nmol/s"]
    L --> Q["SSOUTM\nμg/m³/s"]
    
    M --> R["DESID Scaling & Unit Conversion"]
    N --> R
    O --> R
    P --> R
    Q --> R
    
    R --> S["VDIFF Operator\nEmission injection to model layers"]
```

The emission stream identifiers used throughout the DESID framework are:

| Stream ID | Variable Name | Module | Emission Type |
|-----------|--------------|--------|---------------|
| IBIOSRM | VDEMIS_BI | beis4/beis.F | BEIS biogenic VOCs |
| IMIOGSRM | VDEMIS_ME | megan3/MEGAN_DEFN.F | MEGAN biogenic VOCs + soil NO |
| ILTSRM | VDEMIS_LT | emis/LTNG_DEFN.F | Lightning NO (3D) |
| IMGSRM | VDEMIS_MG | emis/MGEMIS.F | Marine gas-phase species |
| ISMSRM | SSOUTM | emis/SSEMIS.F | Sea spray aerosol mass |

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L685-L764), [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L141), [RUNTIME_VARS.F](CCTM/src/util/util/RUNTIME_VARS.F#L230-L263)

## Biogenic Emissions

CMAQ provides two alternative biogenic emission models that can operate independently or simultaneously. The choice between them — and the ability to use both for different species — is configured through the DESID emission control file.

### BEIS4 (Biogenic Emissions Inventory System)

BEIS4 computes biogenic VOC emissions using a two-layer canopy energy balance model driven by photosynthetically active radiation (PAR) and meteorological fields. It calculates species-specific emission activity factors based on leaf temperature, which is derived from the ambient air temperature plus a canopy-layer temperature correction.

The core algorithm in [beis.F](CCTM/src/biog/beis4/beis.F#L142-L297) processes each grid cell through the following sequence:

1. **Meteorological retrieval**: Extracts 2-meter temperature, cosine of zenith angle, surface pressure, relative humidity, soil temperature, LAI, and friction velocity from the MET_DATA structure.

2. **Leaf energy balance**: Computes direct and diffuse PAR using `GETPARB`, then calculates sunlit and shaded leaf temperatures via the `CLNEW_SUB` subroutine. This solves the canopy radiation transfer equation accounting for leaf absorptivity (α = 0.8) and the extinction coefficient for diffuse radiation (Kd = 0.68).

3. **Temperature correction factors**: For isoprene and MBO, the algorithm applies a non-linear temperature response:

   $$CT = \frac{\exp(37.711 - 0.398570815 \cdot DT)}{1 + \exp(91.301 - DT)}$$

   where DT = 28668.514 / T_leaf. For other VOCs (monoterpenes, sesquiterpenes), simpler exponential relationships are used with coefficients 0.09 and 0.17 respectively.

4. **Emission scaling**: Final emissions combine the base emission factors (SEMIS) with the activity factors, weighted by the fraction of sunlit versus shaded leaves.

BEIS4 was significantly updated in CMAQv5.4 to use 1-meter soil temperature for seasonality (replacing the BIOSW_YN binary leaf-on/leaf-off flag) and to use the meteorological model's LAI directly rather than values from the B3GRD file. The canopy light model was also corrected to use diffuse PAR attenuation coefficients for the shaded canopy layer.

Sources: [beis.F](CCTM/src/biog/beis4/beis.F#L1-L484), [BEIS_DEFN.F](CCTM/src/emis/emis/BEIS_DEFN.F#L1-L147)

### MEGAN3 (Model of Emissions of Gases and Aerosols from Nature)

MEGAN3, introduced in CMAQv5.4, provides a more comprehensive biogenic emission framework with 19 emission classes and six canopy types (needleleaf trees, tropical forest, temperate broadleaf, shrubs, herbaceous, and crops). The implementation is located in [CCTM/src/biog/megan3/](CCTM/src/biog/megan3/) and consists of several key modules:

**Canopy physics** ([megan_fx_mod.f90](CCTM/src/biog/megan3/megan_fx_mod.f90#L1-L3469)): Defines 17 canopy characteristics per type including canopy depth, leaf dimensions, scattering coefficients, leaf IR emissivity, stomatal factors, and temperature lapse rates. The module computes photosynthetic photon flux density (PPFD) partitioning between sunlit and shaded leaves across five canopy layers.

**Emission activity factors**: MEGAN uses 19 emission classes with distinct light and temperature dependencies:
- Light-dependent fraction (LDF) for each class
- Temperature coefficients for light-dependent emissions (CT1, Cleo)
- Temperature coefficients for light-independent emissions (beta)
- Soil moisture activity factors (GAMSM)
- CO2 inhibition factors for isoprene

**Species mapping**: MEGAN output species are mapped to chemical mechanism species through lookup files:

| Mechanism | Mapping File | Species File |
|-----------|-------------|--------------|
| CB05 | MAP_CV2CB05.EXT | SPC_CB05.EXT |
| CB6 | MAP_CV2CB6.EXT | SPC_CB6.EXT |
| CB6-AE7 | MAP_CV2CB6_AE7.EXT | SPC_CB6_AE7.EXT |
| CRACMM1 | MAP_CV2CRACMM1.EXT | SPC_CRACMM1.EXT |
| CRACMM2 | MAP_CV2CRACMM2.EXT | SPC_CRACMM2.EXT |
| RACM2 | MAP_CV2RACM2.EXT | SPC_RACM2.EXT |
| SAPRC07 | MAP_CV2SAPRC07.EXT | SPC_SAPRC07.EXT |
| SAPRC07T | MAP_CV2SAPRC07T.EXT | SPC_SAPRC07T.EXT |

**Soil NO (BDSNP)**: The Biogenic Denitrification Soil NO Parameterization ([BDSNP_MOD.F](CCTM/src/biog/megan3/BDSNP_MOD.F#L1-L1611)) calculates soil NO emissions based on the Steinkamp and Lawrence (2011) framework with 24 soil biome types. It tracks a nitrogen deposition reservoir, dry period duration, and pulse factors following rainfall events. The module was corrected in CMAQv5.5 to fix a bug that overcounted dry hours by 24 time steps per day and to correct the nitrogen deposition reservoir calculation.

Sources: [MEGAN_DEFN.F](CCTM/src/biog/megan3/MEGAN_DEFN.F#L1-L286), [megan_fx_mod.f90](CCTM/src/biog/megan3/megan_fx_mod.f90#L1-L3469), [BDSNP_MOD.F](CCTM/src/biog/megan3/BDSNP_MOD.F#L1-L1611)

### Biogenic Configuration

| Environment Variable | Module | Default | Purpose |
|---------------------|--------|---------|---------|
| CTM_BIOGEMIS_BE | BEIS4 | .FALSE. | Enable inline BEIS biogenic emissions |
| CTM_BIOGEMIS_MG | MEGAN3 | .FALSE. | Enable inline MEGAN biogenic emissions |
| USE_MEGAN_LAI | MEGAN3 | .FALSE. | Use MEGAN-provided LAI values |
| BDSNP_MEGAN | MEGAN3 | .FALSE. | Enable BDSNP soil NO calculation |

BEIS and MEGAN can be activated simultaneously, with species selection controlled through the DESID emission control namelist. This enables hybrid configurations such as using BDSNP soil NO with BEIS VOCs, or MEGAN VOCs with an alternative soil NO scheme.

Sources: [RUNTIME_VARS.F](CCTM/src/util/util/RUNTIME_VARS.F#L230-L237)

## Lightning NO Emissions

The lightning NO module computes nitrogen oxide production from lightning flashes using either inline meteorology-based estimation or assimilated lightning strike data. Lightning is the dominant natural source of NO in the upper troposphere, and its vertical distribution critically affects ozone formation chemistry.

### Calculation Methods

The module [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L1-L685) supports two operational modes determined by the LTNG_FNAME environment variable:

**Inline mode** (LTNG_FNAME = 'INLINE'): NO production is estimated from convective precipitation using either:
- **RC/RCA approach**: The convective rainfall variable (RC for older WRF, RCA for newer versions) from the meteorological input drives a log-linear regression relationship. The regression parameters are set via environment variables, with the transition from linear to log-linear occurring when RC exceeds exp(log-intercept).
- **NLDN approach**: Hourly National Lightning Detection Network strike data are read directly from a separate input file. This provides observationally constrained flash counts.

**File mode**: Pre-computed lightning NO emissions are read from an external gridded file.

### Vertical Distribution

Lightning NO is distributed across model layers following a profile that peaks in the upper troposphere. The module allocates vertical layer information using the VGLVSLT array, which maps the model's sigma-coordinate levels. The number of emission layers (LTLYRS) is set to match the number of vertical layers in the model domain (DESID_LAYS), ensuring the 3D emission field aligns with the transport grid.

The vertical profile shape is controlled by scale factors that ensure the distribution is consistent with literature values for lightning NO production altitude profiles.

### Intercloud-to-Cloud-Ground Ratio

The module uses seasonally varying ICCG (intercloud strikes per cloud-to-ground strike) values:
- Summer (day 90–274): ICCG_SUM
- Winter (all other days): ICCG_WIN

This ratio affects the total flash energy calculation and therefore the total NO production per flash.

Sources: [LTNG_DEFN.F](CCTM/src/emis/emis/LTNG_DEFN.F#L1-L685), [RUNTIME_VARS.F](CCTM/src/util/util/RUNTIME_VARS.F#L242-L273)

### Lightning Configuration

| Environment Variable | Default | Purpose |
|---------------------|---------|---------|
| CTM_LTNG_NO | .FALSE. | Enable inline lightning NO production |
| LTNGNO | 'InLine' | Lightning NO input source ('InLine' or filename) |
| LTNGDIAG | .FALSE. | Enable lightning NO diagnostic output |
| LTNG_ASSIM_DT | — | Lightning assimilation data time step |

Sources: [RUNTIME_VARS.F](CCTM/src/util/util/RUNTIME_VARS.F#L242-L273)

## Marine Emissions

CMAQ includes two distinct marine emission modules that operate over ocean grid cells: marine gas-phase emissions of reactive halogens and dimethyl sulfide (DMS), and sea spray aerosol emissions.

### Marine Gas Emissions (MGEMIS)

The marine gas module [MGEMIS.F](CCTM/src/emis/emis/MGEMIS.F#L1-L711) computes emissions of 12 gas-phase species from the ocean surface:

| Species | Molecular Weight | Description |
|---------|-----------------|-------------|
| MB3, MB2, MBC, MB2C, MBC2 | 129–254 g/mol | Brominated organic compounds |
| CH3I | 142 g/mol | Methyl iodide |
| MIC, MIB, MI2 | 176–268 g/mol | Mixed iodocarbons |
| I2 | 254 g/mol | Molecular iodine |
| HOI | 144 g/mol | Hypoiodous acid |
| DMS | 62 g/mol | Dimethyl sulfide |

The emission calculation depends on:
- **Wind speed at 10m** (U10): Drives gas transfer velocity across the air-sea interface
- **Sea surface temperature** (TSEASFC): Affects solubility and biological production rates
- **Sea ice fraction** (SEAICE): Masks emissions in ice-covered regions
- **Ozone concentration** (LGC_O3): Required for certain halogen activation pathways

The module maps emitted species to the chemical mechanism through the MGSPC_MAP array. When using the CB6R5M_AE7_AQ mechanism (marine halogen variant), all 12 species are active; for other mechanisms, only DMS (species 12) is typically emitted.

Sources: [MGEMIS.F](CCTM/src/emis/emis/MGEMIS.F#L1-L711)

### Sea Spray Aerosol Emissions (SSEMIS)

The sea spray aerosol module [SSEMIS.F](CCTM/src/emis/emis/SSEMIS.F#L1-L1009) computes emissions of sea salt particles based on wind-driven whitecap formation. The implementation follows the Gong (2003) parameterization for the open-ocean source function, with size distribution fitting from Zhang et al. (2005).

**Size distribution**: Emissions are represented using a bimodal lognormal distribution:
- **Accumulation mode**: Geometric mean diameter 0.09–0.30 μm
- **Coarse mode**: Geometric mean diameter 1.78–3.44 μm

The module stores 136 pre-computed lognormal parameter sets (DGNJ, DGNK, SIGJ, SIGK, FNJ, FNK) covering the wind speed range, which are interpolated at runtime.

**Emission drivers**:
- **Wind speed at 10m**: Primary driver through the whitecap coverage fraction (WCAP)
- **Sea surface temperature**: Applied as a scaling factor following Jaeglé et al. (2011)
- **Relative humidity**: Affects the equilibrium particle size through solute weight fraction calculation using the Alduchov-Eskridge saturation vapor pressure approximation

**Output quantities**: The module computes three emission rate fields:
- SSOUTM: Mass emission rate [μg/m³/s]
- SSOUTN: Number emission rate [1/m³/s]  
- SSOUTS: Surface area emission rate [m²/m³/s]

Scaling arrays (SEA_FACTNUM, SEA_FACTSRF) allow runtime adjustment of number and surface area emissions independently of mass emissions.

Sources: [SSEMIS.F](CCTM/src/emis/emis/SSEMIS.F#L1-L1009)

### Marine Configuration

| Environment Variable | Module | Default | Purpose |
|---------------------|--------|---------|---------|
| USE_MARINE_GAS_EMISSION | MGEMIS | .FALSE. (auto-set for CB6R5M_AE7_AQ) | Enable marine gas emissions |
| SSEMDIAG | SSEMIS | .FALSE. | Enable sea spray diagnostic output |
| MGEMDIAG | MGEMIS | .FALSE. | Enable marine gas diagnostic output |

The marine gas emission module is automatically activated when the CB6R5M_AE7_AQ chemical mechanism is selected, as this mechanism includes the marine halogen chemistry necessary to process the emitted species.

Sources: [RUNTIME_VARS.F](CCTM/src/util/util/RUNTIME_VARS.F#L241-L263), [MGEMIS.F](CCTM/src/emis/emis/MGEMIS.F#L217-L223)

## Integration Through DESID

All natural emission modules feed into the DESID emission processing pipeline, which provides a unified interface for scaling, regional masking, species mapping, and unit conversion. The emission retrieval occurs within a SELECT CASE block in [desid_module.F](CCTM/src/emis/emis/desid_module.F#L680-L780):

```
CASE 4 → BEIS     → VDEMIS_BI (mol/s)  → DESID_SCALING → DESID_CONV_UNITS
CASE 5 → Marine Gas → VDEMIS_MG (mol/s) → DESID_SCALING → DESID_CONV_UNITS
CASE 6 → Lightning  → VDEMIS_LT (mol/s) → DESID_SCALING → DESID_CONV_UNITS
CASE 7 → Sea Spray  → SSOUTM (μg/m³/s)  → DESID_SCALING → DESID_CONV_UNITS
CASE 9 → MEGAN      → VDEMIS_ME (mol/s) → DESID_SCALING → DESID_CONV_UNITS
```

The DESID framework converts all emissions to the internal model units (ppmv/s for gas-phase species, μg/m³/s for aerosol mass, m²/mol/s for aerosol surface area, and N/mol/s for aerosol number) before passing them to the vertical diffusion operator. Diagnostic output, when enabled, captures the pre-conversion emission rates for each stream.

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L680-L780)

## Required Input Data

The inline natural emission modules require specific input fields from the meteorological preprocessor (MCIP) and ancillary data files:

| Module | Required MCIP Fields | Ancillary Files |
|--------|---------------------|-----------------|
| BEIS4 | TEMP2, RGRND, PRSFC, RH2, TEMPG, USTAR, Q2, RA, RS, LAI, COSZEN | B3GRD (biogenic land cover) |
| MEGAN3 | TEMP2, RGRND, PRSFC, RH2, TEMPG, USTAR, LAI, COSZEN, SOILTEMP, SOILM | MEGAN canopy/soil input files, soilinp files |
| Lightning | RCA/RC (convective precip), PRSFC, VGLVS | NLDN strike data (optional) |
| Marine Gas | U10, TSEASFC, SEAICE, LON | — |
| Sea Spray | U10, TSEASFC, SEAICE, RH, TEMP, PRES | — |

Sources: [centralized_io_module.F](CCTM/src/cio/centralized_io_module.F#L1-L100), [beis.F](CCTM/src/biog/beis4/beis.F#L146-L219)

## Next Steps

For emission scaling and diagnostic configuration, see [Emission Control and Scaling (DESID)](30-emission-control-and-scaling-desid). To understand how these emissions interact with the full chemistry-transport system, refer to [Inline Emissions Processing](28-inline-emissions-processing) and [Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers).