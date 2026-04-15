The cloud module in CMAQ implements a dual-process architecture that couples **subgrid convective cloud dynamics** and **resolved-scale stratiform cloud physics** with comprehensive **aqueous-phase chemistry** and **wet deposition** calculations. This module operates within the CCTM operator-splitting sequence, processing cloud formation, in-cloud chemical transformation, aerosol scavenging, and precipitation-driven removal as an integrated multiphase system.

The implementation supports multiple chemical mechanism variants through parallel source directories (`acm_ae6`, `acm_ae6_mp`, `acm_ae7`, `acm_ae7_kmt2`, `acm_cracmm`), each tailored to specific aerosol and gas-phase mechanism combinations. Sources: [cldproc_acm.F](CCTM/src/cloud/acm_ae7/cldproc_acm.F#L1-L50), [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L1-L50), [AQ_DATA.F](CCTM/src/cloud/acm_ae7/AQ_DATA.F#L1-L50)

## Architectural Overview

The cloud processing system follows a hierarchical call structure orchestrated by the `CLDPROC` driver, which bifurcates execution into convective and resolved cloud pathways before converging on shared aqueous chemistry and wet deposition output routines.

```mermaid
graph TB
    subgraph "CCTM Time Step"
        A[CCTM Driver] --> B[CLDPROC<br/>Cloud Process Driver]
    end
    
    subgraph "CLDPROC Driver"
        B --> C[RESCLD<br/>Resolved-Scale Cloud]
        B --> D[CONVCLD_ACM<br/>Convective Cloud ACM]
    end
    
    subgraph "Cloud Physics Layer"
        C --> E[SCAVWDEP<br/>Scavenging & Wet Deposition]
        D --> F[ACMCLD<br/>Asymmetrical Convective Mixing]
        D --> G[GETALPHA<br/>Scavenging Coefficients]
    end
    
    subgraph "Aqueous Chemistry Interface"
        E --> H[AQ_MAP<br/>Species Mapper]
        F --> H
        G --> H
    end
    
    subgraph "Aqueous Chemistry Core"
        H --> I[AQCHEM<br/>Aqueous Chemistry Solver]
        I --> J[HLCONST<br/>Henry's Law Constants]
    end
    
    subgraph "Output & Diagnostics"
        I --> K[OPWDEP<br/>Wet Dep Output]
        C --> K
        D --> K
    end
    
    style B fill:#2d5f8a,color:#fff
    style I fill:#c0392b,color:#fff
    style H fill:#e67e22,color:#fff
```

The **CLDPROC** driver ([cldproc_acm.F](CCTM/src/cloud/acm_ae7/cldproc_acm.F#L34-L60)) initializes wet deposition tracking arrays, validates species configuration for output, and invokes both cloud processors sequentially. Each processor independently computes cloud fraction, liquid water content, and cloud lifetime before invoking the aqueous chemistry module through the AQ_MAP interface layer.

## Cloud Process Variants

CMAQ distinguishes two fundamental cloud types, each handled by a dedicated processor with distinct physical parameterizations.

| Processor | Cloud Type | Source File | Key Physics |
|-----------|-----------|-------------|-------------|
| **RESCLD** | Resolved-scale (stratiform) | [rescld.F](CCTM/src/cloud/acm_ae7/rescld.F#L1-L60) | Grid-scale precipitation, layer-integrated water content, Sundqvist cloud fraction scheme |
| **CONVCLD_ACM** | Subgrid convective | [convcld_acm.F](CCTM/src/cloud/acm_ae7/convcld_acm.F#L1-L60) | Asymmetrical Convective Model (ACM), entrainment mixing, cloud lifetime parameterization |
| **ACMCLD** | Convective mixing kernel | [acmcld.f](CCTM/src/cloud/acm_ae7/acmcld.f#L1-L60) | Semi-implicit tridiagonal solver for species transport within convective updrafts |

The **resolved-scale processor** computes cloud properties from grid-resolved meteorological fields: cloud water content (QC), ice content (QI), rain (QR), snow (QS), and graupel (QG). Cloud fraction is derived from relative humidity thresholds following the Sundqvist et al. (1989) parameterization, with critical humidity values computed per Mocko and Cotton (1995) for consistency with WRF. Sources: [rescld.F](CCTM/src/cloud/acm_ae7/rescld.F#L60-L120)

The **convective processor** uses the Asymmetrical Convective Model (ACM) based on Pleim and Chang (1992), which implements non-local upward mixing analogous to Blackadar's scheme with gradual downward subsidence to the next lower model level. The ACMCLD kernel ([acmcld.f](CCTM/src/cloud/acm_ae7/acmcld.f#L60-L120)) solves the mixing equations using a semi-implicit tridiagonal matrix algorithm with Crank-Nicolson weighting (CRANKP = 0.5).

## Aqueous Chemistry Module

The aqueous chemistry core ([aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L50-L100)) computes concentration changes for 15 gas-phase surrogates and up to 70 aerosol surrogates across 3 aerosol modes (Aitken, Accumulation, Coarse) within 64 liquid-phase species. The module implements a fixed-point iterative solver with mass conservation constraints.

### Gas-Phase Surrogates

The module tracks 15 gas-phase species that partition into cloud droplets based on Henry's Law equilibrium:

| Surrogate | Chemical Species | Role in Aqueous Chemistry |
|-----------|-----------------|--------------------------|
| SO₂ | Sulfur Dioxide | Primary S(IV) precursor for sulfate formation |
| HNO₃ | Nitric Acid | Contributes to cloud acidity and nitrate formation |
| N₂O₅ | Dinitrogen Pentoxide | Hydrolysis pathway to nitrate |
| CO₂ | Carbon Dioxide | Buffer system for cloudwater pH |
| NH₃ | Ammonia | Primary neutralizing base |
| H₂O₂ | Hydrogen Peroxide | Major S(IV) → S(VI) oxidant (pH-independent) |
| O₃ | Ozone | S(IV) → S(VI) oxidant (pH-dependent) |
| FOA | Formic Acid | Organic acid contributor to acidity |
| MHP | Methyl Hydrogen Peroxide | Secondary S(IV) oxidant |
| PAA | Peroxyacetic Acid | Secondary S(IV) oxidant |
| H₂SO₄ | Sulfuric Acid | Direct sulfate source |
| HCl | Hydrogen Chloride | Chloride contributor to acidity |
| GLY | Glyoxal | SOA precursor via aqueous oxidation |
| MGLY | Methylglyoxal | SOA precursor via aqueous oxidation |
| HO | Hydroxyl Radical | Universal aqueous oxidant |

Sources: [AQ_DATA.F](CCTM/src/cloud/acm_ae7/AQ_DATA.F#L40-L80)

### Sulfate Formation Pathways

The aqueous chemistry module implements five parallel oxidation pathways for S(IV) to S(VI) conversion, following Jacobson (1997) and Alexander et al. (2009):

```mermaid
graph LR
    subgraph "S(IV) Pool"
        A[SO₂·H₂O] 
        B[HSO₃⁻]
        C[SO₃²⁻]
    end
    
    subgraph "Oxidation Pathways"
        D[H₂O₂ pathway<br/>pH-independent]
        E[O₃ pathway<br/>pH-dependent]
        F[MHP pathway<br/>minor oxidant]
        G[PAA pathway<br/>minor oxidant]
        H[O₂ metal catalysis<br/>Fe/Mn catalyzed]
    end
    
    subgraph "Product"
        I[S(VI) / SO₄²⁻]
    end
    
    A --> D
    B --> D
    B --> E
    C --> E
    B --> F
    B --> G
    B --> H
    
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
    
    style A fill:#3498db,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#3498db,color:#fff
    style I fill:#e74c3c,color:#fff
```

The H₂O₂ pathway dominates at low pH (pH < 5), while the O₃ pathway becomes significant at higher pH. The metal-catalyzed O₂ oxidation pathway depends on soluble Fe and Mn concentrations, with day/night-dependent Fe(III) oxidation states following Alexander et al. (2009). Sources: [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L60-L85), [AQ_DATA.F](CCTM/src/cloud/acm_ae7/AQ_DATA.F#L100-L130)

### Aqueous-Phase SOA Formation

Secondary organic aerosol formation occurs through aqueous oxidation of glyoxal (GLY) and methylglyoxal (MGLY), following Carlton et al. (2008). The reaction scheme computes production rates as:

- **d[GLY]/dt** = -k_GLY × [GLY] × [OH] (oxidation loss)
- **d[MGLY]/dt** = -k_MGLY × [MGLY] × [OH] (oxidation loss)
- **d[ORGC]/dt** = yield × (oxidation products) (SOA production)

The produced organic carbon (ORGC) is treated as cloud-processed SOA and redistributed to the aerosol modes after cloud evaporation. Sources: [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L78-L82), [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L1550-L1650)

## Scavenging and Wet Deposition

The scavenging module ([scavwdep.F](CCTM/src/cloud/acm_ae7/scavwdep.F#L1-L60)) computes removal of species through two mechanisms: **in-cloud scavenging** (nucleation scavenging of aerosols into cloud droplets) and **below-cloud washout** (rainout of interstitial aerosols and soluble gases).

### Scavenging Coefficients

The `GETALPHA` subroutine ([getalpha.F](CCTM/src/cloud/acm_ae7/getalpha.F#L1-L60)) calculates three scavenging coefficients for Aitken-mode aerosols based on Brownian collection theory:

| Coefficient | Physical Quantity | Units | Depends On |
|-------------|-------------------|-------|------------|
| ALFA0 | Number scavenging rate | s⁻¹ | Aitken number concentration, LWC |
| ALFA2 | Surface area scavenging rate | s⁻¹ | Aitken surface area, LWC |
| ALFA3 | Mass scavenging rate | s⁻¹ | Aitken mass, LWC |

The coefficients are computed from cloud droplet characteristics (geometric mean diameter DGC, number concentration NC) derived from liquid water content (LWC) using the Bower and Choularton (1992) parameterization. Aerosol diffusivities and Peclet numbers determine collection efficiency. Sources: [getalpha.F](CCTM/src/cloud/acm_ae7/getalpha.F#L60-L120), [getalpha.F](CCTM/src/cloud/acm_ae7/getalpha.F#L120-L180)

### Wet Deposition Output

The `OPWDEP` subroutine ([opwdep.F](CCTM/src/cloud/acm_ae7/opwdep.F#L1-L60)) manages the CTM_WET_DEP_1 output file, writing hourly cumulative wet deposition for gas-phase species (kg ha⁻¹), aerosol species (kg ha⁻¹, ha⁻¹ for number, m² ha⁻¹ for surface area), non-reactive species, and tracer species. The H⁺ wet deposition is tracked separately in mmol liter⁻¹ units. Sources: [opwdep.F](CCTM/src/cloud/acm_ae7/opwdep.F#L60-L120)

## Species Mapping Architecture

The `AQ_MAP` interface ([aq_map.F](CCTM/src/cloud/acm_ae7/aq_map.F#L1-L60)) translates between the CMAQ mechanism-specific species ordering and the fixed aqueous chemistry array layout. This mapping layer handles:

1. **Gas-phase mapping**: 15 AQCHEM gas surrogates mapped from mechanism-specific CGRID species using surrogate weighting for mechanisms with multiple species representing the same aqueous surrogate
2. **Aerosol mapping**: Aerosol species mapped across 3 modes (Aitken, Accumulation, Coarse) with molecular weight and density conversion
3. **Surrogate redistribution**: After aqueous chemistry, species are redistributed back to the mechanism-specific arrays with mass conservation enforcement

The `AQ_DATA` module ([AQ_DATA.F](CCTM/src/cloud/acm_ae7/AQ_DATA.F#L1-L100)) defines the fixed surrogate tables and runtime pointer initialization that links mechanism-specific species indices to aqueous chemistry array positions.

## Henry's Law Equilibrium

The `HLCONST` function ([hlconst.F](CCTM/src/cloud/acm_ae7/hlconst.F#L1-L60)) computes temperature-dependent Henry's Law constants for 277 substances using the van't Hoff equation:

**K_H(T) = K_H(298.15) × exp[E × (1/298.15 - 1/T)]**

For 19 dissociating species, the effective Henry's Law constant accounts for aqueous-phase dissociation equilibria:

**K_H_eff = K_H × (1 + K₁/[H⁺] + K₁×K₂/[H⁺]² + ...)**

This treatment is critical for species like SO₂, HNO₃, NH₃, and organic acids whose aqueous-phase speciation strongly depends on cloudwater pH. Sources: [hlconst.F](CCTM/src/cloud/acm_ae7/hlconst.F#L60-L120), [hlconst.F](CCTM/src/cloud/acm_ae7/hlconst.F#L120-L200)

## Aqueous Chemistry Solver Variants

CMAQ provides two solver implementations for aqueous chemistry:

| Variant | Directory | Solver Type | Key Characteristics |
|---------|-----------|-------------|---------------------|
| **Legacy Fixed-Point** | `acm_ae7/` | Iterative fixed-point | Custom iterative solver with adaptive timestep; ~2600 lines in aqchem.F |
| **KPP Rosenbrock** | `acm_ae7_kmt2/` | KPP-generated Rosenbrock | Auto-generated from KPP-2.2.3; sparse Jacobian; Rodas3/Ros2/Ros3/Ros4 methods |

The KPP variant ([aqchem_Integrator.F90](CCTM/src/cloud/acm_ae7_kmt2/aqchem_Integrator.F90#L1-L80)) implements Rosenbrock methods following Hairer and Wanner (1996), with adaptive timestep control and sparse linear algebra. The mass transfer coefficients (KMTF, KMTB) are computed per Schwartz (1986) in the initialization module ([aqchem_Initialize.F90](CCTM/src/cloud/acm_ae7_kmt2/aqchem_Initialize.F90#L1-L80)).

## Mechanism-Specific Configurations

The cloud module variants correspond to specific chemical mechanism and aerosol model combinations:

| Cloud Directory | Mechanism | Aerosol Model | Notes |
|-----------------|-----------|---------------|-------|
| `acm_ae6` | CB6r3, RACM2, SAPRC07 | AE6 | Baseline 3-mode aerosol |
| `acm_ae6_mp` | CB6r3 with Hg | AE6 | Includes mercury aqueous chemistry |
| `acm_ae7` | CB6r5, CRACMM1 | AE7 | Updated aerosol speciation |
| `acm_ae7_kmt2` | CB6r5, SAPRC07 | AE7 | KPP Rosenbrock solver variant |
| `acm_cracmm` | CRACMM1/2 | AE7i | Community multiphase mechanism |

Sources: [CCTM/src/cloud/ directory structure](CCTM/src/cloud#L1-L50), [MECHS README](CCTM/src/MECHS/README.md#L1-L30)

## Integration with Instrumented Models

The cloud module integrates with CMAQ's instrumented models through conditional compilation:

- **ISAM** (`#ifdef isam`): Source-apportioned wet deposition tracking with species tags for convective and total deposition. Sulfur tracking tags (SO4_AQH2O2, SO4_AQO3, SO4_AQFEMN) partition sulfate formation by oxidation pathway. Sources: [convcld_acm.F](CCTM/src/cloud/acm_ae7/convcld_acm.F#L60-L80), [rescld.F](CCTM/src/cloud/acm_ae7/rescld.F#L60-L80)

- **DDM-3D** (`#ifdef sens`): Sensitivity of wet deposition and aqueous chemistry to emission perturbations. Gradient arrays track sensitivity of POLC, CEND, REMOV, and HPWDEP to each sensitivity parameter. Sources: [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L40-L55), [aq_map.F](CCTM/src/cloud/acm_ae7/aq_map.F#L40-L50)

- **STM** (`STM` runtime variable): Sulfur tracking model integration with precursor mapping and sulfate species indexing. Sources: [convcld_acm.F](CCTM/src/cloud/acm_ae7/convcld_acm.F#L50-L55), [rescld.F](CCTM/src/cloud/acm_ae7/rescld.F#L50-L55)

## Key Physical Parameters

| Parameter | Symbol | Typical Value | Source |
|-----------|--------|---------------|--------|
| Water density | H2ODENS | 1000 kg m⁻³ | [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L65-L70) |
| Scavenging efficiency | SCVEFF | 100% | [aqchem.F](CCTM/src/cloud/acm_ae7/aqchem.F#L65-L70) |
| Cloud droplet GSD | SIGC | 1.2 | [getalpha.F](CCTM/src/cloud/acm_ae7/getalpha.F#L40-L45) |
| Particle density | RHOPART | 1000 kg m⁻³ | [getalpha.F](CCTM/src/cloud/acm_ae7/getalpha.F#L40-L45) |
| Crank-Nicolson weight | CRANKP | 0.5 | [acmcld.f](CCTM/src/cloud/acm_ae7/acmcld.f#L50-L55) |
| Min Aitken mass threshold | — | 1.0×10⁻⁶ μg m⁻³ | [getalpha.F](CCTM/src/cloud/acm_ae7/getalpha.F#L100-L110) |

## Recent Developments

CMAQ v5.5 introduced significant refactoring of the cloud module mapping architecture ([Release Notes](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Aqueous-Chemistry-Scavenging-and-Wet-Deposition.md#L1-L20)). The refactoring consolidated multiple mapped vectors used in species translation from CGRID to local arrays within `scavwdep` and `aqchem`, reducing maintenance burden and enabling all cloud chemical schemes to leverage STM and ISAM instrumentation uniformly. A bug fix for AE2AQ surrogates corrected aerosol-to-aqueous surrogate mapping for species with mode mismatches, ensuring correct in-cloud treatment and post-cloud redistribution of inert aerosol species.

## Next Steps

For deeper exploration of related systems:

- **[Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers)** — Understand the gas-phase mechanisms that provide precursor species for aqueous chemistry
- **[Aerosol Dynamics and Thermodynamics](14-aerosol-dynamics-and-thermodynamics)** — Explore the AE6/AE7 aerosol models that define the particle populations scavenged by clouds
- **[Dry Deposition and Air-Surface Exchange](17-dry-deposition-and-air-surface-exchange)** — Complementary removal processes operating alongside wet deposition
- **[Process Analysis (IPR, IRR, Budget Tool)](25-process-analysis-ipr-irr-budget-tool)** — Diagnostic tools for quantifying contributions of cloud processes to species budgets