The Community Regional Atmospheric Chemistry Multiphase Mechanism (CRACMM) represents a fundamental evolution in chemical mechanism design for the CMAQ modeling system. Unlike traditional gas-phase-only mechanisms, CRACMM couples gas-phase photochemistry with explicit secondary organic aerosol (SOA) formation, treating the entire pool of atmospheric reactive organic carbon (ROC) as an integrated system. This page examines the three CRACMM variants available in CMAQv5.5, their architectural structure, species and reaction definitions, and the compilation workflow that transforms mechanism definition files into executable Fortran modules.

Sources: [CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md#L1-L106)

## Mechanism Architecture and Variants

CRACMM inherits its structural lineage from RACM2 and RACM, extending them with multiphase chemistry capabilities. Three variants are distributed with CMAQ, each targeting different scientific use cases:

| Variant | Photochemistry | Key Characteristics | Reaction Count | Aerosol Treatment | Cloud Chemistry |
|---------|---------------|---------------------|----------------|-------------------|-----------------|
| `cracmm1_aq` | CRACMMv1.0 base | Original release; phenolic SOA, monoterpene nitrates, HAP placeholders | ~479 | aero7 | `acm` |
| `cracmm1amore_aq` | CRACMMv1.0 + AMORE | AMORE v1.0 isoprene condensation added | ~479 | aero7 | `acm` |
| `cracmm2` | CRACMMv2.0 | AMORE v1.2, updated monoterpene chemistry, styrene, HO₂/NO₃ heterogeneous uptake | ~499 | aero7 | `acm` |

The mechanism definition files reside under `$CMAQ_HOME/CCTM/src/MECHS/` with each variant in its own subdirectory. The file structure follows a consistent pattern:

```
cracmm2/
├── mech_cracmm2.def              # Mechanism definition (reactions + rate constants)
├── GC_cracmm2.nml                # Gas-phase species namelist (182 species)
├── AE_cracmm2.nml                # Aerosol species namelist
├── NR_cracmm2.nml                # Non-reactive species (NH₃, HCl)
├── CSQY_DATA_cracmm2             # Photolysis rate table (32 photolytic reactions)
├── pa_cracmm2.ctl                # Process analysis control file
├── SpecDef_cracmm2.txt           # COMBINE postprocessing species definitions
├── CMAQ_Control_DESID_cracmm2.nml # DESID emission mapping rules
├── cracmm2_speciesdescription.csv # Species metadata with SMILES strings
├── RXNS_DATA_MODULE.F90          # Generated: reaction data module
└── RXNS_FUNC_MODULE.F90          # Generated: reaction function module
```

Sources: [CCTM/src/MECHS/cracmm2/](CCTM/src/MECHS/cracmm2/mech_cracmm2.def#L1-L1393), [CCTM/src/MECHS/cracmm1_aq/](CCTM/src/MECHS/cracmm1_aq/mech_cracmm1_aq.def#L1-L1915), [CCTM/src/MECHS/cracmm1amore_aq/](CCTM/src/MECHS/cracmm1amore_aq/mech_cracmm1amore_aq.def#L1-L1944), [CCTM/src/MECHS/README.md](CCTM/src/MECHS/README.md#L1-L95)

## Core Design Principles

### Reactive Organic Carbon (ROC) Framework

CRACMM's defining innovation is its treatment of ROC as a continuous spectrum rather than discrete lumped species. The mechanism employs a volatility-oxygen-carbon (VOC) basis set for SOA precursors, categorizing organic compounds along two axes: volatility (SVOC, IVOC, LVSOA, HVSOA) and functional group composition (alkane-like vs. oxygenated).

The namelist structure encodes this through systematic naming conventions. Gas-phase species such as `VROCP1ALK`, `VROCP2ALK`, `VROCN2OXY8` represent vapor-phase SOA precursors partitioned by volatility class (P1-P6 for alkane-like, N1-N2 for oxygenated) and oxidation state. Corresponding aerosol-phase species like `AROCP1ALK`, `AROCN2OXY8` capture the condensed-phase products.

Sources: [GC_cracmm2.nml](CCTM/src/MECHS/cracmm2/GC_cracmm2.nml#L1-L189), [AE_cracmm2.nml](CCTM/src/MECHS/cracmm2/AE_cracmm2.nml#L1-L62)

### Representative Structure Metadata

Every CRACMM species carries explicit metadata enabling chemical traceability beyond traditional lumped mechanisms. The gas-phase species namelist includes columns for representative compound name (`RepCmp`), explicit/lumped classification (`ExplicitorLumped`), EPA DTXSID identifier, and SMILES string. This metadata infrastructure supports emission mapping validation, inter-mechanism comparison, and regulatory reporting.

The species description CSV file provides human-readable mappings from species abbreviations (e.g., `API` → "Alpha-pinenes and other cyclic terpenes with one double bond") to their chemical identity.

Sources: [GC_cracmm2.nml](CCTM/src/MECHS/cracmm2/GC_cracmm2.nml#L1-L100), [cracmm2_speciesdescription.csv](CCTM/src/MECHS/cracmm2/cracmm2_speciesdescription.csv#L1-L80)

### Elemental Balance Tracking

CRACMM2 introduces explicit carbon, nitrogen, and silicon imbalance tracking through `DELTA_C`, `DELTA_N`, and `DELTA_SI` pseudo-species. These appear in reactions where the stoichiometry is intentionally unbalanced to represent mass transfer to untracked species (e.g., CO₂, which CMAQ does not simulate). The sign convention is critical: negative delta indicates net production of the element in untracked form, while positive delta indicates net loss from the tracked system. These species are declared in the `ELIMINATE` block and excluded from the solver state vector.

Sources: [mech_cracmm2.def](CCTM/src/MECHS/cracmm2/mech_cracmm2.def#L108-L120)

## Reaction Mechanism Structure

The mechanism definition file (`.def`) encodes the complete chemical system using a domain-specific syntax. Each reaction follows the pattern:

```
<LABEL> REACTANTS = PRODUCTS # RATE_CONSTANT;
```

The rate constant syntax supports four reference types:
- `/REFERENCE` — photolysis rate (resolved by photolysis module at runtime)
- `*REFERENCE` — multiplication by a rate constant or operator
- `~REFERENCE` — heterogeneous uptake rate
- `?REFERENCE` — operator production (counter species)

CRACMM2 contains 499 reactions spanning inorganic photochemistry, alkane oxidation, aromatic chemistry, biogenic VOC oxidation (isoprene, monoterpenes, sesquiterpenes), SOA formation pathways, and heterogeneous processes. The reaction labels use a systematic convention: `R###` for core reactions, `TRP###` for terpene-specific reactions, `ROCARO##` for aromatic chemistry, `ROCOXY##` for oxygenated ROC oxidation, and `HET_##` for heterogeneous uptake.

Photolysis rates are resolved through a lookup table (`CSQY_DATA_cracmm2`) containing 32 photolytic reactions across 6 temperature levels (210–310 K) and 7 inline wavelength bands derived from FAST-JX averaging techniques.

Sources: [mech_cracmm2.def](CCTM/src/MECHS/cracmm2/mech_cracmm2.def#L200-L400), [CSQY_DATA_cracmm2](CCTM/src/MECHS/cracmm2/CSQY_DATA_cracmm2#L1-L60)

## Species Classification

CRACMM organizes species into four groups defined by their namelist files:

**Gas-phase species (GC)** — 182 species including inorganic radicals (HO, HO₂, NO₃), stable inorganics (O₃, HNO₃, SO₂), organic precursors (ISO, API, LIM, TOL, XYL), peroxy radicals (ISOP, APIP1, TOLP), SOA vapors (VROC* series), and counter species (DELTA_*). Each entry specifies molecular weight, dry deposition surrogate, wet scavenging surrogate, gas-to-aerosol and gas-to-aqueous phase mapping, and transport/output flags.

**Aerosol species (AE)** — 62 species partitioned across Aitken, Accumulation, and Coarse modes. These include inorganic ions (ASO4, ANH4, ANO3), SOA products (ASOAT, AGLY, AHOM, AELHOM), primary aerosol components (AEC, AOTHR, APOC, APNCOM), crustal species (ASOIL, AFE, AAL, ACA), sea spray components (ASEACAT), and isoprene-derived SOA (AISO3NOS, AISO3OS, AISO4, AISO5). Each aerosol species carries mode flags, optical property references, and dry/wet deposition surrogates.

**Non-reactive species (NR)** — Currently NH₃ and HCl, which participate in gas-aerosol partitioning thermodynamics but not in gas-phase chemical transformations.

**Tracer species (TR)** — Defined separately in `trac0/` and `trac1/` directories, used for transport-only studies without chemistry.

Sources: [GC_cracmm2.nml](CCTM/src/MECHS/cracmm2/GC_cracmm2.nml#L1-L189), [AE_cracmm2.nml](CCTM/src/MECHS/cracmm2/AE_cracmm2.nml#L1-L62), [NR_cracmm2.nml](CCTM/src/MECHS/cracmm2/NR_cracmm2.nml#L1-L9)

## Process Analysis Integration

The `pa_cracmm2.ctl` file defines comprehensive process analysis (IPR/IRR) configurations for CRACMM2. It establishes chemical families for diagnostic output:

| Family Category | Families Defined | Purpose |
|----------------|------------------|---------|
| Nitrogen cycling | NOX, NOZ, ORG_NO₃, PANS | Ozone production efficiency analysis |
| Radical budgets | HOX, RO2S, RO2NS, RO2OS, RO3S | Radical propagation and termination |
| VOC source classes | ANTHRO_VOC, BIO_VOC | Source apportionment of oxidation pathways |
| SOA precursors | ISOPRENE_VOC, ISOPRENE_SOA, VROC_* families | SOA formation pathway tracking |
| Aromatic chemistry | AROM_RO2S | Aromatic SOA contribution analysis |

The IRR (Integrated Reaction Rate) outputs compute ozone production efficiency metrics (OxPROD/OxLOSS, NOZ production, NOX loss), RO₂ fate branching (reaction with NO vs. HO₂ vs. RO₂), and new HOₓ production sources (photolysis, O₃ + alkene, heterogeneous losses). Heterogeneous uptake of HO₂, NO₂, and NO₃ is explicitly tracked as radical and NOₓ loss pathways.

Sources: [pa_cracmm2.ctl](CCTM/src/MECHS/cracmm2/pa_cracmm2.ctl#L1-L243)

## DESID Emission Mapping

The `CMAQ_Control_DESID_cracmm2.nml` file provides the emission-to-mechanism species mapping for the Detailed Emissions Scaling, Isolation, and Diagnostics module. It contains over 250 default mapping rules covering:

- **Inorganic gases**: NO, NO₂, HONO, CO, SO₂, SULF, NH₃, HCl
- **Oxygenated VOCs**: ACD, ACT, ALD, HCHO, GLY, MGLY, HKET, MEK, UALD
- **Alkanes**: ETH, HC3, HC5, HC10, ECH4 (emitted methane above background)
- **Alkenes/alkynes**: ETE, OLT, OLI, ACE
- **Aromatics**: BEN, TOL, XYL, EBZ, NAPH, PHEN, CSL, BALD, STY
- **Biogenic VOCs**: ISO, API, LIM, SESQ, MCT, MOH, PROG
- **Hazardous air pollutants**: ACRO, BDE13
- **SOA vapors**: VROC* series (alkane and oxygenated)
- **Organic acids**: ORA1, ORA2
- **Glycols/alcohols**: ETEG, EOH

The mapping syntax specifies region scope ('EVERYWHERE'), emission stream ('ALL'), emission surrogate name, CMAQ mechanism species, phase/mode, scale factor (default 1.0), basis ('UNIT'), and operation ('a' for additive). Users must verify that their emission inventory species names match the surrogate names in this file, particularly for ROC-ALK series identifiers.

Sources: [CMAQ_Control_DESID_cracmm2.nml](CCTM/src/MECHS/cracmm2/CMAQ_Control_DESID_cracmm2.nml#L1-L100)

## CRACMM1 to CRACMM2 Evolution

CRACMM2 incorporates five major scientific updates relative to CRACMM1:

1. **AMORE isoprene condensation v1.2** — Updated from the v1.0 mechanism used in CRACMM1AMORE, improving isoprene-derived SOA yield predictions and formaldehyde production pathways.

2. **Monoterpene chemistry revision** — Based on Schwantes et al. (ACP 2020), with an assumed 65/35 α-pinene/β-pinene emission ratio. Second-generation monoterpene nitrates, hydrolysis losses, photolysis losses, and revised NOₓ cycling products are now included.

3. **Heterogeneous uptake** — Added HO₂ and NO₃ heterogeneous uptake rates consistent with Zhu et al. (2024, ACP), providing a sink for radicals and NOₓ on aerosol surfaces.

4. **Styrene chemistry** — MCM-based styrene (STY) oxidation mechanism with six reactions covering OH, HO₂, NO, NO₃, MO₂, and ACO₃ pathways, producing benzaldehyde (BALD) and aromatic SOA precursors.

5. **ECH₄ species** — Emitted methane (ECH₄) added to capture CH₄ emissions above background concentrations, with oxidation producing MO₂ radicals.

CRACMM2 also renamed XYL/EBZ species for clarity (no chemistry changes) and reduced the reaction count from ~550 in CRACMM1AMORE to ~500 through mechanism consolidation, while maintaining chemical fidelity.

Sources: [CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md#L1-L50), [mech_cracmm2.def](CCTM/src/MECHS/cracmm2/mech_cracmm2.def#L108-L130)

## Compilation Workflow

CRACMM mechanisms are compiled into CMAQ through the `chemmech` utility located at `UTIL/chemmech/`. The compilation transforms the `.def` mechanism definition file and namelist files into Fortran modules that the CCTM gas-phase chemistry solver consumes:

```mermaid
flowchart LR
    A[mech_*.def\nReaction definitions] --> B[chemmech\nUTIL/chemmech/src/]
    C[GC_*.nml\nGas species] --> B
    D[AE_*.nml\nAerosol species] --> B
    E[NR_*.nml\nNon-reactive] --> B
    F[CSQY_DATA_*\nPhotolysis table] --> B
    B --> G[RXNS_DATA_MODULE.F90\nReaction data arrays]
    B --> H[RXNS_FUNC_MODULE.F90\nReaction rate functions]
    G --> I[CCTM build\nMechanism subdirectory]
    H --> I
    I --> J[cmaq.exe\nCompiled model]
```

The build process is controlled by the `Mechanism` environment variable in the CMAQ build scripts (`config_cmaq.csh`). Setting `setenv Mechanism cracmm2` selects the CRACMM2 subdirectory. The chemmech utility parses the `.def` file, resolves rate constant references against the photolysis table, generates the reaction data and function modules, and copies them to the mechanism subdirectory where the CCTM Makefile includes them in the compilation.

A known incompatibility exists with GCC: CRACMM namelists contain trailing comments for species metadata that GCC's Fortran compiler rejects at runtime. When building with GCC, these trailing comments must be removed from `GC_cracmm2.nml`, `AE_cracmm2.nml`, and `NR_cracmm2.nml`.

Sources: [chemmech.f](UTIL/chemmech/src/chemmech.f#L1-L80), [CCTM/src/MECHS/README.md](CCTM/src/MECHS/README.md#L1-L95), [CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md#L52-L65)

## Key Scientific Considerations

**Formaldehyde performance** — CRACMM1 exhibited a systematic low bias in HCHO predictions (~factor of 2). CRACMM2 addresses this through updated monoterpene HCHO yields, AMORE v1.2 isoprene chemistry, and revised aromatic oxidation pathways. Since formaldehyde is a hazardous air pollutant and a major contributor to photochemical ozone production, this improvement directly impacts risk assessment accuracy.

**IEPOX uptake rate** — A bug in the sulfate-catalyzed IEPOX uptake rate (incorrect nucleophile HSO₄⁻) was identified and corrected in CMAQv5.5. The fix increases gas-phase sulfate (less sulfate consumed as organosulfate) and decreases total organic aerosol mass.

**Biogenic emissions with MEGAN** — Two bugs affecting CRACMM1/CRACMM1AMORE with MEGAN biogenic emissions were fixed: CO emission mapping to SLOWROC (previously missing) and semivolatile ROC species mapping to the DESID file (previously unmapped, causing emission loss).

**Mechanism selection** — CRACMM is released as a research mechanism. For regulatory applications, users should evaluate CRACMM predictions against observed data for their specific domain and period. The [CB6, RACM, and SAPRC Mechanisms](20-cb6-racm-and-saprc-mechanisms) page documents the established operational mechanisms for comparison.

Sources: [CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Community-Regional-Atmospheric-Chemistry-Multiphase-Mechanism-(CRACMM).md#L1-L106)

## Related Resources

- For mechanism compilation details, see [Chemical Mechanism Compilation Workflow](12-chemical-mechanism-compilation-workflow)
- For gas-phase solver integration, see [Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers)
- For emission mapping configuration, see [Inline Emissions Processing](28-inline-emissions-processing)
- For comparison with alternative mechanisms, see [CB6, RACM, and SAPRC Mechanisms](20-cb6-racm-and-saprc-mechanisms)
- For adding custom mechanisms, see [Adding and Customizing Chemical Mechanisms](21-adding-and-customizing-chemical-mechanisms)
- External CRACMM repository with supporting data and emission mapping tools: [USEPA/CRACMM](https://github.com/USEPA/CRACMM)