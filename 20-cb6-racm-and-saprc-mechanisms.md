The CMAQ modeling system implements three primary families of gas-phase photochemical mechanisms—Carbon Bond 6 (CB6), Regional Atmospheric Chemistry Mechanism (RACM), and State Air Pollution Research Center (SAPRC)—each paired with aerosol dynamics modules (aero6, aero7, aero7i) and aqueous-phase chemistry (aq). These mechanisms translate atmospheric emissions into chemical transformations through explicit and lumped species representations, governing ozone formation, secondary organic aerosol (SOA) production, and pollutant removal pathways. Understanding their structural differences, compilation workflow, and application domains is essential for selecting and customizing mechanisms for specific air quality studies.

## Mechanism Architecture and Compilation Pipeline

Chemical mechanisms in CMAQ follow a two-stage architecture: a human-readable mechanism definition file (`mech.def`) specifies reactions, rate constants, and species relationships, which the CHEMMECH preprocessor converts into compiled Fortran modules (`RXNS_DATA_MODULE.F90` and `RXNS_FUNC_MODULE.F90`). These modules are linked with the CCTM solver during compilation, establishing static data structures for species indexing, reaction ordering, and rate constant evaluation.

```mermaid
flowchart TD
    A[mech_*.def<br/>Mechanism Definition File] -->|REACTIONS block| B[CHEMMECH Preprocessor<br/>UTIL/chemmech/src]
    C[GC_*.nml<br/>Gas Species Namelist] -->|USE_SPCS_NAMELISTS| B
    D[AE_*.nml<br/>Aerosol Species Namelist] -->|USE_SPCS_NAMELISTS| B
    E[NR_*.nml<br/>Non-Reactive Namelist] -->|USE_SPCS_NAMELISTS| B
    
    B -->|Parse & Validate| F[Elemental Balance Check]
    B -->|Generate| G[RXNS_DATA_MODULE.F90<br/>Species arrays, reaction lists,<br/>rate constants, stoichiometry]
    B -->|Generate| H[RXNS_FUNC_MODULE.F90<br/>Species mapping functions,<br/>photolysis references]
    B -->|Generate| I[CSQY_DATA_*<br/>Cross-sections &<br/>quantum yields]
    
    G -->|Compile with| J[CCTM Source Code<br/>CCTM/src/gas, CCTM/src/aero]
    H -->|Compile with| J
    J --> K[CMAQ Executable<br/>cctm_v54.exe]
    
    I -->|Runtime Input| L[Photolysis Module<br/>CCTM/src/phot]
    L --> K
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style G fill:#e8f5e9
    style H fill:#e8f5e9
    style K fill:#fce4ec
```

The CHEMMECH processor reads six sequential blocks from the mechanism definition file: mechanism name, operator definitions (SPECIAL), eliminated species (ELIMINATE), reaction definitions (REACTIONS), constant rate expressions (CONSTANTS), and functional rate dependencies (FUNCTIONS) [UTIL/chemmech/README.md#L1-L414](UTIL/chemmech/README.md#L1-L414). Rate constant syntax supports Arrhenius expressions (`A@E` for A·exp(-E/T)), temperature power laws (`A^N` for A·(T/300)^N), Troe falloff formulations (`k₀ & kᵢ & F & n`), and reference multiplications (`K<RXX>` to copy rate from reaction RXX, `/JXXX` for photolysis scaling) [CCTM/src/MECHS/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.def#L1-L100](CCTM/src/MECHS/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.def#L1-L100).

## Comparative Overview of Mechanism Families

| Characteristic | CB6 (Carbon Bond 6) | RACM2 (Regional Atmospheric Chemistry) | SAPRC07 (State Air Pollution Research Center) |
|---|---|---|---|
| **Design Philosophy** | Bond-based lumping groups molecules by carbon bond type | Species-based grouping with explicit intermediate representation | Explicit compound representation with lumped surrogates for complex mixtures |
| **Gas Species Count** | 127 (cb6r3_ae7_aq) | ~117 total species (54 stable organic, 17 inorganic) | 150+ species with extended isoprene chemistry |
| **Reaction Count** | ~200-250 core reactions | 356 reactions | 400+ reactions |
| **Aromatic Treatment** | TOL, XYL, BEN with TO2/XLO2/BZO2 peroxy radicals | TOL, XYL, BEN with TOLRO2/XYLRO2/BENZRO2; separate high/low NOx pathways | ARO1/ARO2 with detailed ring-opening products (CRES, OPEN, CAT1) |
| **Isoprene Chemistry** | ISOP → ISO2 → ISPD/ISPX/HPLD/EPOX pathway with IEPOX SOA | ISO with MVK/MACR products; less detailed epoxydiol treatment | Extended isoprene with ISOPOOH, IEPOX, and heterogeneous uptake (saprc07tic variants) |
| **Terpene Representation** | TERP (generic) + APIN (α-pin explicit) with TRPRXN counter | API + LIM with SESQ (sesquiterpene) and multiple SOA counters | API, LIM, SESQ with separate peroxy radical treatments |
| **Halogen Chemistry** | Cl₂, Cl, HOCl, ClO, ClNO₂, ClNO₃, FMCL with marine parameterization | Simplified halogen ozone loss over seawater | ClNO₂ production from N₂O₅ heterogeneous uptake |
| **SOA Framework** | aero7 with volatility basis (VSVPO*, VLVOO*, VLVPO* surrogates) | aero6 with oligomerization and aging reactions | aero6/aero7i with isoprene epoxydiol uptake and organosulfate formation |
| **Primary Use Case** | Regulatory modeling, ozone attainment, long-term trend analysis | Regional studies requiring balanced detail and computational efficiency | Mechanistic research, SOA-focused studies, detailed VOC speciation |
| **Source Files** | [mech_cb6r3_ae7_aq.def](CCTM/src/MECHS/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.def#L1-L566), [mech_cb6r5_ae7_aq.def](CCTM/src/MECHS/cb6r5_ae7_aq/mech_cb6r5_ae7_aq.def) | [mech_racm2_ae6_aq.def](CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def#L1-L1285) | [mech_saprc07tc_ae6_aq.def](CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def#L1-L1249), [mech_saprc07tic_ae7i_aq.def](CCTM/src/MECHS/saprc07tic_ae7i_aq/mech_saprc07tic_ae7i_aq.def) |

Sources: [CCTM/src/MECHS/README.md](CCTM/src/MECHS/README.md#L1-L95), [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6).md#L1-L184), [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Regional-Atmospheric-Chemistry-Mechanism-(RACM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Regional-Atmospheric-Chemistry-Mechanism-(RACM).md#L1-L53), [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-State-Air-Pollution-Research-Center-(SAPRC).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-State-Air-Pollution-Research-Center-(SAPRC).md#L1-L11), [CCTM/src/MECHS/cb6r3_ae7_aq/RXNS_DATA_MODULE.F90](CCTM/src/MECHS/cb6r3_ae7_aq/RXNS_DATA_MODULE.F90#L1-L120)

## Carbon Bond 6 (CB6) Mechanism Family

The CB6 mechanism family employs a bond-centered lumping strategy where organic compounds are grouped by the type of carbon bonds they contain (single, double, aromatic), enabling efficient representation of complex VOC mixtures with a moderate number of model species. The mechanism tracks peroxy radical chemistry through generic operators (RO2, C2O3, CXO3, MEO2, XO2, XO2H, XO2N) that represent ensemble behavior of structurally similar radicals.

### CB6 Variants and Key Features

| Variant | Species | Notable Extensions | Application |
|---|---|---|---|
| cb6r3_ae7_aq | 127 gas | CB6 revision 3 with aero7 SOA | Default regulatory mechanism (CMAQv5.3-5.4) |
| cb6r5_ae7_aq | 127 gas | CB6 revision 5: 41 updated rate constants, 6 photolysis updates, NO₂+OH+H₂O reaction | Improved ozone prediction, humid regions [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6).md#L28-L60) |
| cb6r5hap_ae7_aq | 127+ gas | Hazardous Air Pollutants (HAPs) extension | Air toxics assessment |
| cb6r5_ae7_aqkmt2 | 127 gas | Kinetic mass transfer (kmt2) for cloud chemistry | Two-way cloud-aerosol interaction studies |
| cb6r5m_ae7_aq | 130+ gas | Marine halogen + DMS chemistry (Cl, Br, I, DMS, MSA) | Hemispheric simulations, marine boundary layer [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Carbon-Bond-6-Mechanism-(CB6).md#L110-L160) |

### Core Reaction Structure

The CB6 mechanism organizes reactions into functional groups: inorganic core (R1-R52, covering O₃-NOₓ-HOₓ-SO₂ chemistry), carbonyl oxidation (R53-R130, covering C2O3/CXO3/RO2/MEO2 pathways), alkene/alkane oxidation (R131-R148, covering OLE/IOLE/ETH/ETHA/PAR), isoprene chemistry (R149-R170, covering ISOP/ISO2/ISPD/ISPX/HPLD/EPOX), aromatic oxidation (R171-R179, covering BENZENE/TOL/XYL pathways), and terpene chemistry (R171-R174, covering TERP/APIN/SESQ) [CCTM/src/MECHS/mechanism_information/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.md](CCTM/src/MECHS/mechanism_information/cb6r3_ae7_aq/mech_cb6r3_ae7_aq.md#L1-L200).

Species namelists define four groups with process flags: gas species (GC) with dry deposition velocities, wet scavenging surrogates, and gas-to-aerosol/aqueous transfer mappings; aerosol species (AE) with thermodynamic properties; non-reactive species (NR) for passive transport; and tracer species (TR) for source apportionment studies [CCTM/src/MECHS/cb6r3_ae7_aq/GC_cb6r3_ae7_aq.nml](CCTM/src/MECHS/cb6r3_ae7_aq/GC_cb6r3_ae7_aq.nml#L1-L134). The `SULRXN` counter species tracks sulfate production from SO₂+OH for the Sulfur Tracking Model (STM), while `ISOPRXN` and `TRPRXN` enable SOA mass tracking from isoprene and terpene oxidation pathways.

## Regional Atmospheric Chemistry Mechanism (RACM2)

RACM2 provides a species-based representation intended for conditions ranging from remote to polluted atmospheres across the tropospheric column. The mechanism distinguishes explicit stable compounds from lumped surrogates, maintaining separate treatments for inorganic intermediates (O3P, O1D, HO, HO2), stable inorganic species, organic intermediates (peroxy radicals, carbonyls), and stable organic compounds.

### RACM2 Architecture

RACM2 comprises 356 reactions across 117 total species: 17 stable inorganic, 4 inorganic intermediates, 54 stable organic (4 primarily biogenic), and 42 organic intermediates [CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def](CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def#L1-L50). The mechanism uses distinct naming conventions from CB6—peroxy radicals are labeled MO2, ETHP, ACO3, XO2, RO2C rather than the CB6's C2O3/CXO3/MEO2/XO2 system, and carbonyl species include ACD (acetaldehyde), ALD (higher aldehydes), ACT (acetone), UALD (unsaturated aldehydes), MEK (methyl ethyl ketone), HKET (hydroxy ketones), MACR (methacrolein), MVK (methyl vinyl ketone), GLY (glyoxal), MGLY (methylglyoxal) [CCTM/src/MECHS/mechanism_information/racm2_ae6_aq/mech_racm2_ae6_aq.md](CCTM/src/MECHS/mechanism_information/racm2_ae6_aq/mech_racm2_ae6_aq.md#L1-L80).

### SOA and Heterogeneous Chemistry

RACM2 integrates with the aero6 aerosol module through counter species (ALK5RXN, ISOPRXN, TRPRXN, SESQRXN, TOLNRXN/TOLHRXN, XYLNRXN/XYLHRXN, BNZNRXN/BNZHRXN) that track SOA precursor formation from specific oxidation pathways. The mechanism includes heterogeneous uptake reactions for N₂O₅ and NO₂, oligomerization reactions for SOA species, and aging reactions for primary organic carbon. A simplified halogen chemistry parameterization applies first-order ozone loss over oceanic grid cells, with thresholds for OPEN+SURF > 0.001 to activate the chemistry [CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def](CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def#L50-L100).

### Known Issues and Corrections

CMAQv5.4 corrected two categories of bugs in RACM2: (1) BEIS biogenic emission profile now correctly generates monoterpene emissions for RACM2 speciation, and (2) kinetics corrections including rate constant sign fix for R040, updated HCHO photolysis raw data files (HCHO_MOL_RACM2, HCHO_RAD_RACM2), and CSQY_DATA.F initialization fix [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Regional-Atmospheric-Chemistry-Mechanism-(RACM).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-Regional-Atmospheric-Chemistry-Mechanism-(RACM).md#L1-L53).

Sources: [CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def](CCTM/src/MECHS/racm2_ae6_aq/mech_racm2_ae6_aq.def#L1-L100), [CCTM/src/MECHS/mechanism_information/racm2_ae6_aq/mech_racm2_ae6_aq.md](CCTM/src/MECHS/mechanism_information/racm2_ae6_aq/mech_racm2_ae6_aq.md#L1-L80)

## State Air Pollution Research Center (SAPRC) Mechanism Family

SAPRC mechanisms, developed by William Carter at UC Riverside, employ explicit compound representation with lumped surrogates for complex mixtures, emphasizing detailed aromatic and isoprene chemistry pathways. The `tc` suffix indicates " Carter" modifications for CMAQ compatibility, while `tic` denotes extended isoprene chemistry with epoxydiol (IEPOX) formation and heterogeneous uptake.

### SAPRC Variants

| Variant | Aerosol Module | Key Features |
|---|---|---|
| saprc07tc_ae6_aq | aero6 | Base SAPRC07 with CMAQ adaptations, aero6 SOA |
| saprc07tic_ae7i_aq | aero7i | Extended isoprene (IEPOX, ISOPOOH), aero7i with inorganic iodine |
| saprc07tic_ae7i_aqkmt2 | aero7i | Above + kinetic mass transfer for cloud chemistry |

The `saprc07tic_ae6i_aq` and `saprc07tic_ae6i_aqkmti` variants were removed in CMAQv5.4 and are no longer maintained [DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-State-Air-Pollution-Research-Center-(SAPRC).md](DOCS/Release_Notes/CMAQ-Release-Notes:-Chemistry:-State-Air-Pollution-Research-Center-(SAPRC).md#L1-L11).

### Aromatic Chemistry Detail

SAPRC07 distinguishes aromatic oxidation through ARO1 and ARO2 surrogate species, with separate treatment for naphthalene (NAPHTHAL) producing PAHRO2 peroxy radicals. Ring-opening products include CRES (cresol), OPEN (ring-opened carbonyls), CAT1 (catechol), and CRON (nitrated phenols). The mechanism implements high/low NOₓ branching for aromatic peroxy radicals (ARO2MN+NO vs ARO2MN+HO₂), producing different SOA precursor yields (BNZNRXN/BNZHRXN counters) [CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def](CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def#L1-L100).

### Extended Isoprene Chemistry (tic variants)

The `saprc07tic` mechanisms implement the full isoprene oxidation pathway including ISOPOOH (isoprene hydroperoxide) formation from ISOPO₂+HO₂ reactions, IEPOX (isoprene epoxydiol) production from ISOPOOH, and heterogeneous uptake of IEPOX on acidic aerosol to form AISO3 SOA. This chemistry significantly impacts SOA predictions in isoprene-rich regions (southeastern US, tropical forests) and requires the aero7i aerosol module for proper representation of inorganic iodine coupling [CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def](CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def#L50-L100).

Sources: [CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def](CCTM/src/MECHS/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.def#L1-L100), [CCTM/src/MECHS/mechanism_information/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.md](CCTM/src/MECHS/mechanism_information/saprc07tc_ae6_aq/mech_saprc07tc_ae6_aq.md#L1-L80)

## Mechanism Selection and Compilation

### Selection Criteria

Choose mechanisms based on simulation objectives:

- **Regulatory ozone/PM modeling**: cb6r5_ae7_aq provides the most validated and computationally efficient option for attainment demonstrations
- **Marine/hemispheric studies**: cb6r5m_ae7_aq includes DMS and halogen chemistry essential for marine boundary layer representation
- **Air toxics assessment**: cb6r5hap_ae7_aq extends CB6 with hazardous air pollutant species
- **SOA-focused research**: saprc07tic_ae7i_aq provides the most detailed isoprene SOA chemistry; saprc07tc_ae6_aq offers detailed aromatic SOA pathways
- **Balanced regional studies**: racm2_ae6_aq provides intermediate complexity with good performance across diverse environments

### Compilation Workflow

Mechanism selection occurs at build time through the `Mechanism` environment variable in the CMAQ build script. Setting `Mechanism=cb6r5_ae7_aq` directs the build system to source files from `CCTM/src/MECHS/cb6r5_ae7_aq/`, including the pre-compiled `RXNS_DATA_MODULE.F90` and `RXNS_FUNC_MODULE.F90` Fortran modules [CCTM/src/MECHS/README.md](CCTM/src/MECHS/README.md#L1-L95).

For custom mechanisms, the CHEMMECH utility in `UTIL/chemmech/` processes a `mech.def` file and species namelists (GC, AE, NR) to generate new Fortran modules. The workflow requires: (1) compiling CHEMMECH with `bldit_chemmech.csh`, (2) setting runtime environment variables (MECHDEF, gc_matrix_nml, ae_matrix_nml, nr_matrix_nml), and (3) executing the run script to produce output modules [UTIL/chemmech/README.md](UTIL/chemmech/README.md#L1-L200).

### EBI Solver Compatibility Warning

The Euler Backward Iterative (EBI) photochemistry solver is hardcoded to specific Fortran data modules and species namelist names. Modifying mechanism species or reactions requires generating a new EBI solver using the `UTIL/create_ebi` utility. The Rosenbrock and SMVGEAR solvers do not have this constraint and accept modified mechanism modules without additional compilation steps [CCTM/src/MECHS/README.md](CCTM/src/MECHS/README.md#L60-L70).

Sources: [CCTM/src/MECHS/README.md](CCTM/src/MECHS/README.md#L1-L95), [UTIL/chemmech/README.md](UTIL/chemmech/README.md#L1-L200)

## Next Steps

For comprehensive mechanism customization workflows, proceed to [Adding and Customizing Chemical Mechanisms](21-adding-and-customizing-chemical-mechanisms). To understand how gas-phase chemistry integrates with the broader CCTM solver architecture, review [Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers). For the latest generation mechanism with explicit molecular structure representation, consult [CRACMM (Community Regional Atmospheric Chemistry Multiphase Mechanism)](19-cracmm-community-regional-atmospheric-chemistry-multiphase-mechanism).