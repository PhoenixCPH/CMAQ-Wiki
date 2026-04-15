The aerosol module in CMAQ's Chemistry Transport Model (CCTM) implements a modal representation of atmospheric particulate matter, resolving microphysical processes including nucleation, condensation, coagulation, and thermodynamic gas-particle partitioning. The architecture separates concerns across three parallel implementations — `aero6`, `aero7`, and `cracmm` — each sharing a common algorithmic core but differing in species definitions and SOA parameterization to support different chemical mechanisms.

Sources: [aero_driver.F](CCTM/src/aero/aero7/aero_driver.F#L1-L50), [README.md](CCTM/src/aero/aero6/README.md#L1-L26)

## Modal Aerosol Representation

CMAQ represents the aerosol size distribution as a superposition of three log-normal modes, each characterized by number concentration (0th moment), surface area (2nd moment), and mass (3rd moment). This modal approach enables computationally efficient tracking of particle evolution while preserving the essential physics of size-dependent processes.

The three modes correspond to physically distinct particle populations:

| Mode | Suffix | Default Diameter | Sigma_g | Physical Regime |
|------|--------|------------------|---------|-----------------|
| Aitken | I | 15 nm | 1.70 | Fresh nucleation, high number |
| Accumulation | J | 80 nm | 2.00 | Aged particles, maximum surface area |
| Coarse | K | 600 nm | 2.20 | Mechanical generation (dust, sea spray) |

Sources: [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L70-L78), [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L100-L105)

The modal parameters are bounded to ensure numerical stability: geometric mean diameters range from 1 nm to 100 μm depending on mode, while geometric standard deviations are constrained between 1.05 and 2.5001. The `FIXED_sg` flag controls whether the standard deviation evolves dynamically or remains fixed during `GETPAR` calculations.

Sources: [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L88-L103)

## Architectural Overview

The aerosol processing pipeline follows a strict operator-splitting sequence within each grid cell and time step. The `AERO` driver orchestrates data extraction from the main concentration array (`CGRID`), delegates to the process-specific subroutines, and writes updated concentrations back.

```mermaid
flowchart TD
    A[AERO Driver] --> B[Extract aerosol species from CGRID]
    B --> C[Extract gas precursors from CGRID]
    C --> D[Extract SOA vapors from CGRID]
    D --> E[AEROPROC - Core Microphysics]
    
    E --> E1[ORGAER - SOA partitioning]
    E1 --> E2[GETPAR - Update size parameters]
    E2 --> E3[VOLINORG - Inorganic mass transfer]
    E3 --> E4[GETCOAGS - Coagulation coefficients]
    E4 --> E5[Modal dynamics time stepping]
    E5 --> E6[Mode merging]
    E6 --> E7[GETPAR - Final size parameters]
    
    E --> F[Update aerosol species to CGRID]
    F --> G[Update precursors to CGRID]
    G --> H[Update SOA vapors to CGRID]
    H --> I[Compute budget diagnostics]
```

Sources: [aero_driver.F](CCTM/src/aero/aero7/aero_driver.F#L270-L350), [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L310-L700)

The critical insight is that `AEROPROC` consolidates what were previously separate `AEROPROC` and `AEROSTEP` subroutines, combining all microphysical processes into a single call. This restructuring eliminated intermediate state inconsistencies and simplified the budget tracking architecture.

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L105-L115)

## Secondary Organic Aerosol (SOA) Partitioning

The `ORGAER` subroutine implements equilibrium absorptive partitioning between the gas and particle phases using the two-product framework extended to multiple volatility bins. Each SOA species is defined by its effective saturation concentration (C*), enthalpy of vaporization, mass-based stoichiometric coefficient (α), and O:C ratio.

The SOA definition table in `SOA_DEFN.F` declares 85 potential partitioning SVOCs spanning anthropogenic (alkanes, aromatics, PAHs) and biogenic (isoprene, monoterpenes, sesquiterpenes) precursors, plus primary organic aerosol (POA) components. The `oa_type` structure captures the thermodynamic parameters governing gas-particle partitioning:

Sources: [SOA_DEFN.F](CCTM/src/aero/aero7/SOA_DEFN.F#L60-L100)

| Parameter | Symbol | Unit | Physical Meaning |
|-----------|--------|------|------------------|
| Alpha | α | (μg/m³)/(μg/m³) | Mass-based stoichiometric yield |
| C* | C* | μg/m³ | Effective saturation concentration at 298 K |
| Enthalpy | ΔH_vap | J/mol | Enthalpy of vaporization |
| O:C | — | — | Oxygen-to-carbon atomic ratio |
| OM:OC | — | — | Organic mass to organic carbon ratio |

Sources: [SOA_DEFN.F](CCTM/src/aero/aero7/SOA_DEFN.F#L52-L62)

The volatility basis set (VBS) approach is evident in the species naming convention: `ALVOO1`, `ALVOO2` (low-volatility oxygenated OA), `ASVOO1`-`ASVOO3` (semi-volatile oxygenated OA), and `AIVPO1` (intermediate-volatility POA). Each bin spans one order of magnitude in C*, from 10⁻² to 10³ μg/m³.

Sources: [SOA_DEFN.F](CCTM/src/aero/aero7/SOA_DEFN.F#L100-L145)

## Inorganic Thermodynamic Equilibrium

The `VOLINORG` subroutine manages gas-particle mass transfer for inorganic constituents using a hybrid approach: fine modes (Aitken and accumulation) are equilibrated instantaneously with the gas phase via ISORROPIA II, while the coarse mode undergoes dynamic mass transfer with multiple sub-timesteps using the H⁺ flux-limiting method of Pilinis et al. (2000).

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L615-L660)

ISORROPIA II solves the thermodynamic equilibrium problem for the K⁺-Ca²⁺-Mg²⁺-NH₄⁺-Na⁺-SO₄²⁻-NO₃⁻-Cl⁻-H₂O aerosol system. The implementation handles multiple composition regimes determined by the sulfate ratio (mol NH₄⁺ / mol SO₄²⁻) and ambient relative humidity:

```mermaid
flowchart LR
    A[Input: Total inorganic mass] --> B{Sulfate Ratio}
    B -->|SR < 1.0| C[Sulfate-rich + free acid]
    B -->|1.0 ≤ SR < SR_wet| D[Sulfate-rich, no acid]
    B -->|SR ≥ SR_wet| E[Sulfate-poor]
    
    C --> F{RH vs DR_NH4HSO4}
    D --> G{RH regime}
    E --> H{RH vs DR_NH4_2SO4}
    
    F -->|Low RH| I[NH4HSO4 solid]
    F -->|High RH| J[Aqueous solution]
    
    G --> K[NH4HSO4 + letovicite + NH4_2SO4]
    G --> L[Aqueous solution]
    
    H -->|Low RH| M[NH4_2SO4 solid]
    H -->|High RH| N[Aqueous solution]
```

Sources: [isorev.f](CCTM/src/aero/aero6/isorev.f#L20-L120)

The nine inorganic species tracked are: NH₄⁺, NO₃⁻, Cl⁻, SO₄²⁻, Na⁺, Mg²⁺, K⁺, Ca²⁺, and H⁺. The hybrid approach uses a cutoff of 0.05 μg/m³ to determine when coarse-mode dynamic calculations are necessary; below this threshold, the coarse mode is treated as negligible.

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L660-L700)

## Coagulation Dynamics

Coagulation is computed using either analytical approximations (`FASTCOAG_FLAG = .TRUE.`, default) or Gauss-Hermite numerical quadrature (`FASTCOAG_FLAG = .FALSE.`). The analytical method in `GETCOAGS` implements the correction factor approach documented by Whitby et al. (1991), with precomputed lookup tables for free-molecular and near-continuum regimes.

Sources: [coags.f](CCTM/src/aero/aero7/coags.f#L15-L60)

The coagulation calculation resolves both intramodal (within-mode) and intermodal (between-mode) processes:

| Process | Modes Involved | Moments Affected | Physical Effect |
|---------|----------------|------------------|-----------------|
| Intramodal Aitken | I ↔ I | M0, M2 | Number loss, surface area redistribution |
| Intramodal Accumulation | J ↔ J | M0, M2 | Number loss, surface area redistribution |
| Intermodal | I → J | M0, M2, M3 | Mass transfer from Aitken to Accumulation |

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L350-L410)

The two-moment option (`COAG_MOMENTS = 2`) assumes constant modal standard deviation and derives the second moment from the third moment change via the scaling relationship M2 ∝ M3^(2/3). The three-moment option (`COAG_MOMENTS = 3`, default) independently evolves M0, M2, and M3, providing more accurate size distribution evolution at modest computational cost.

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L520-L560)

## Modal Dynamics and Mode Merging

The time-stepping scheme advances each moment concentration using analytical solutions to the modal dynamics equations from Binkowski and Roselle (2003). For the Aitken mode number concentration, the governing equation takes the form:

**dM₀/dt = -B·M₀ - A·M₀²**

with solution:

**M₀(t+Δt) = [B·M₀·exp(-B·Δt)] / [B + A·M₀·(1 - exp(-B·Δt))]**

where A represents intramodal coagulation and B represents intermodal coagulation with the accumulation mode.

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L430-L460)

Mode merging activates when the Aitken mode mass growth rate exceeds the accumulation mode growth rate AND the Aitken mode number concentration exceeds the accumulation mode number concentration. The merging algorithm computes the intersection diameter of the two log-normal distributions using `GETAF`, then transfers fractions of number, surface area, and mass using error function integrals:

**F_num = 0.5 · erfc(X_num)**

where X_num is derived from the intersection diameter normalized by the geometric mean diameter and standard deviation.

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L600-L680)

## Heterogeneous Chemistry

The `AEROSOL_CHEMISTRY` module manages 55 heterogeneous uptake reactions on aerosol surfaces. Key reactions include N₂O₅ hydrolysis (the dominant nocturnal NOₓ sink), IEPOX reactive uptake (isoprene-derived SOA formation), and halogen activation chemistry (ClNO₂, BrNO₃, iodine species).

Sources: [AEROSOL_CHEMISTRY.F](CCTM/src/aero/aero7/AEROSOL_CHEMISTRY.F#L35-L95)

The reaction rate computation depends on aerosol surface area (second moment), molecular speed, and uptake coefficient (γ). The module precomputes molecular weight-dependent factors for the mean molecular speed calculation:

**c̄ = C_factor · √T**

where C_factor = √(8R/π·MW) is computed once during initialization.

Sources: [AEROSOL_CHEMISTRY.F](CCTM/src/aero/aero7/AEROSOL_CHEMISTRY.F#L120-L145)

## Data Structures and Memory Layout

The `spcs_type` derived type in `AERO_DATA.F` encapsulates all aerosol species metadata. Each of the 139 potential aerosol species carries mode-dependent names, density, minimum concentration thresholds, gas-phase equilibrium partner, reaction counter species, and volatility classification (REV, IRV, or NVL).

Sources: [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L115-L150)

The concentration arrays follow a consistent layout: `AEROSPC_CONC(NSPCSD, N_MODE)` stores speciated mass in μg/m³, while `MOMENT0_CONC(N_MODE)`, `MOMENT2_CONC(N_MODE)`, and `MOMENT3_CONC(N_MODE)` store the zeroth, second, and third moments. The minimum concentration floor of 1.0×10⁻²³ μg/m³ prevents numerical underflow during transport.

Sources: [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L80-L86)

## Process Budget Tracking

Budget arrays track the contribution of each physical process to concentration changes. The four budget categories are:

- **AERO_COND**: Condensation/evaporation of condensable vapors
- **AERO_COAG**: Particle-particle coagulation losses
- **AERO_NPF**: New particle formation via binary nucleation
- **AERO_GROWTH**: Mode merging and residual growth

Sources: [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L140-L160), [aero_driver.F](CCTM/src/aero/aero7/aero_driver.F#L250-L270)

## Module Variants

Three aerosol module variants coexist in the codebase:

| Variant | Mechanism Compatibility | SOA Treatment | Primary Use |
|---------|------------------------|---------------|-------------|
| aero6 | CB6, RACM, SAPRC | Traditional 2-product | Operational simulations |
| aero7 | CB6r5, RACM2 | Extended VBS + POA aging | Enhanced organic chemistry |
| cracmm | CRACMM1, CRACMM2 | Full CRACMM SOA framework | Next-generation mechanism |

Sources: [README.md](CCTM/src/aero/aero6/README.md#L1-L10), [aero_driver.F](CCTM/src/aero/aero7/aero_driver.F#L1-L50)

## Development Considerations

When modifying the aerosol module, maintain the operator-splitting sequence: SOA partitioning must precede inorganic equilibrium because organic mass affects water uptake calculations. The `GETPAR` subroutine must be called after any process that modifies speciated mass to recompute mode diameters, densities, and standard deviations.

The DDM-3D sensitivity implementation (`#ifdef sens`) propagates sensitivities through all aerosol processes using parallel arrays (`S_AEROSPC_CONC`, `S_SO4RATE`, `S_PRECURSOR_CONC`). Any modification to the forward model requires corresponding updates to the sensitivity calculations.

Sources: [aero_driver.F](CCTM/src/aero/aero7/aero_driver.F#L65-L75), [AERO_DATA.F](CCTM/src/aero/aero7/AERO_DATA.F#L45-L55)

## Key References

The aerosol module implementation is documented in:

1. Binkowski, F.S. and S.J. Roselle, "Models-3 Community Multiscale Air Quality (CMAQ) model aerosol component 1: Model Description," J. Geophys. Res., Vol 108, No D6, 4183, 2003.
2. Binkowski, F.S. and U. Shankar, "The Regional Particulate Matter Model 1. Model description and preliminary results," J. Geophys. Res., Vol 100, No D12, 26101-26209, 1995.
3. Whitby, E.R., P.H. McMurry, U. Shankar, and F.S. Binkowski, "Modal Aerosol Dynamics Modeling," Report 600/3-91/020, U.S. EPA, 1991.
4. Fountoukis, C. and A. Nenes, "ISORROPIA II: a computationally efficient thermodynamic equilibrium model," Atmos. Chem. Phys., 7, 4639-4659, 2007.
5. Capaldo, K.P., C. Pilinis, and S.N. Pandis, "A computationally efficient hybrid approach for dynamic gas/aerosol transfer," Atmos. Environ., 34(21):3617-3627, 2000.

Sources: [aero_subs.F](CCTM/src/aero/aero7/aero_subs.F#L190-L210)

## Next Steps

For related aerosol topics, continue to:
- [Cloud Processes and Aqueous Chemistry](15-cloud-processes-and-aqueous-chemistry) — wet scavenging and in-cloud chemistry
- [Dry Deposition and Air-Surface Exchange](17-dry-deposition-and-air-surface-exchange) — particle deposition velocities
- [CRACMM](19-cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism) — the chemical mechanism driving SOA precursor formation
- [Process Analysis](25-process-analysis-ipr-irr-budget-tool) — diagnostic tools for aerosol process attribution