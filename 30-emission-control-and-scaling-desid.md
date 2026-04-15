The Detailed Emissions Scaling, Isolation, and Diagnostics (DESID) module is CMAQ's central emissions processing engine. It transforms raw emission inputs—from offline gridded files, point sources, and inline calculated sources—into properly scaled, unit-consistent emission rates that feed the vertical diffusion module. DESID provides granular control over emission manipulation through a namelist-driven rule system that supports spatial masking, stream grouping, chemical family aggregation, and customizable diagnostic output.

Sources: [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L14-L24), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L20-L70)

## Architecture and Integration

DESID operates as an embedded subsystem within the CCTM time-stepping loop. Initialization occurs once during model startup, followed by repeated driver calls at each transport-chemistry cycle. The module maintains four dedicated source files that separate concerns: parameter definitions, global state variables, core processing logic, and utility routines.

```mermaid
graph TB
    subgraph "CCTM Time-Stepping Loop"
        VD[vdiffproc.F]
    end
    
    subgraph "DESID Module"
        INIT[DESID_INIT]
        DRV[DESID_DRIVER]
        GET[DESID_GET_EMIS]
        RULES[DESID_PROCESS_RULES]
    end
    
    subgraph "Emission Sources"
        GR3D[Gridded Files<br/>GR3D]
        PT3D[Point Sources<br/>PT3D_DEFN]
        BEIS[BEIS Biogenic]
        MEGAN[MEGAN Biogenic]
        LTNG[Lightning NO]
        MGEM[Marine Gas]
        AERO[Aerosol Emissions]
    end
    
    subgraph "Configuration"
        CTRL[CMAQ_Control_DESID.nml]
        MAP[CMAQ_Control_DESID_MECH.nml]
        MISC[CMAQ_Control_Misc.nml]
    end
    
    subgraph "Output"
        VDIFF[VDEMIS_DIFF → vdiff]
        DIAG[Diagnostic Files]
        LOG[Log Diagnostics]
    end
    
    VD -->|"call"| INIT
    VD -->|"call each timestep"| DRV
    INIT --> CTRL
    INIT --> MAP
    INIT --> MISC
    INIT --> RULES
    DRV -->|"diagnostic mode"| GET
    DRV -->|"real mode"| GET
    GET --> GR3D
    GET --> PT3D
    GET --> BEIS
    GET --> MEGAN
    GET --> LTNG
    GET --> MGEM
    GET --> AERO
    GET --> VDIFF
    GET --> DIAG
    GET --> LOG
```

The integration point resides in [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L85-L85), where `DESID_INIT` is invoked during the initialization phase at line 310, and `DESID_DRIVER` is called during each emission processing step at line 490.

Sources: [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L83-L90), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L308-L312), [vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L488-L490), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L75-L87)

## Module Structure

The DESID source code is organized into four Fortran modules, each with a distinct responsibility in the emission processing pipeline.

| Module | File | Responsibility | Key Exports |
|--------|------|----------------|-------------|
| Parameter Module | [desid_param_module.F](CCTM/src/emis/emis/desid_param_module.F) | Defines data structures for namelist parsing, region masks, area normalization rules, and size distribution mappings | `DESID_RULES_TYPE`, `DESID_AREA_TYPE`, `DESID_REG_TYPE`, `DESID_SD_TYPE` |
| Variables Module | [desid_vars.F](CCTM/src/emis/emis/desid_vars.F) | Declares global state including emission arrays, stream metadata, scaling factor structures, molecular weight lookup tables (208 species), and diagnostic configurations | `VDEMIS_DIFF`, `DESID_FAC`, `DESID_STREAM_LAB`, `Desid_Emvar_Table` |
| Core Module | [desid_module.F](CCTM/src/emis/emis/desid_module.F) | Implements initialization (`DESID_INIT`), timestep driver (`DESID_DRIVER`), and the main emission retrieval routine (`DESID_GET_EMIS`) that orchestrates all source submodules | `DESID_INIT`, `DESID_DRIVER`, `DESID_GET_EMIS` |
| Utility Module | [desid_util.F](CCTM/src/emis/emis/desid_util.F) | Provides helper routines for rule stream resolution, diagnostic species mapping, online rule generation for fertilizer NH3 subtraction and sulfuric acid phase transfer | `DESID_GET_RULE_STREAMS`, `DESID_DIAG_MAP_SPEC`, `DESID_GET_ONLINE_RULES` |

Sources: [desid_param_module.F](CCTM/src/emis/emis/desid_param_module.F#L28-L100), [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L20-L157), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L69-L71), [desid_util.F](CCTM/src/emis/emis/desid_util.F#L20-L30)

## Configuration Interface

DESID reads configuration from three namelist files, each serving a distinct purpose in the control hierarchy. The control files are identified by environment variables set in the CMAQ runscript.

```mermaid
graph LR
    subgraph "Environment Variables"
        E1[DESID_CTRL_NML]
        E2[DESID_CHEM_CTRL_NML]
    end
    
    subgraph "Namelist Files"
        F1[CMAQ_Control_DESID.nml<br/>Mechanism-independent]
        F2[CMAQ_Control_DESID_${MECH}.nml<br/>Mechanism-specific mapping]
        F3[CMAQ_Control_Misc.nml<br/>Chemical families, ELMO]
    end
    
    E1 --> F1
    E2 --> F2
    
    F1 --> S1[General Options<br/>Desid_MaxLays]
    F1 --> S2[Area Normalization<br/>Desid_Area_Nml]
    F1 --> S3[Size Distribution<br/>Desid_Sd_nml]
    F1 --> S4[Region Definitions<br/>Desid_Reg_nml]
    F1 --> S5[Stream Families<br/>Desid_StreamFam]
    F1 --> S6[Diagnostics<br/>Desid_Diag]
    
    F2 --> R1[DESID_Rules_nml<br/>Scaling rules]
    
    F3 --> C1[Chemical Families<br/>Family definitions]
```

Sources: [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L18-L24), [CMAQ_Control_DESID.nml](CCTM/src/emis/emis/CMAQ_Control_DESID.nml#L1-L22)

## Emission Scaling Rule System

The core of DESID's control capability is the chemical mapping rule system. Each rule in the `DESID_Rules_nml` array maps emission surrogates to CMAQ species with spatial, stream, and operational specificity.

### Rule Field Definitions

| Field | Description | Example Values |
|-------|-------------|----------------|
| Region Label | Geographic scope for the rule | `'EVERYWHERE'`, `'KENTUCKY'`, `'WATER'` |
| Stream Label | Emission stream identifier | `'ALL'`, `'BIOG'`, `'LTNG'`, `'MOBILE'`, `'SEASPRAY'` |
| Emission Surrogate | Variable name on emission file | `'NO'`, `'NO2'`, `'POC'`, `'PNCOM'`, `'ALL'` |
| CMAQ Species | Internal model species name | `'NO'`, `'ASO4'`, `'AEC'`, `'ALL'` |
| Phase/Mode | Physical phase or aerosol mode | `'GAS'`, `'FINE'`, `'COARSE'`, `'ALL'` |
| Scale Factor | Numerical multiplier | `1.0`, `0.5`, `2.0`, `0.0` |
| Basis | Unit conversion approach | `'UNIT'`, `'MASS'`, `'MOLE'` |
| Operator | Rule application method | `'a'` (add), `'m'` (multiply), `'o'` (overwrite) |

Sources: [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L31-L71)

### Operator Semantics

The operator field determines how each rule interacts with previously applied rules for the same species-stream combination:

- **`'a'` (Add)**: Appends a new scaling instruction. Used for initial mappings and additive adjustments. Multiple `'a'` rules for the same target accumulate additively.
- **`'m'` (Multiply)**: Locates existing scaling instructions matching the rule's features and multiplies them by the specified factor. The `'BASIS'` parameter is ignored for multiply operations.
- **`'o'` (Overwrite)**: Replaces existing scaling instructions with the new factor. Used to zero out emissions or reset specific stream-species combinations.

### Basis and Unit Conversion

The basis field controls how DESID handles unit conversions when mapping between emission surrogates and CMAQ species. DESID maintains a molecular weight lookup table with 208 entries covering species across all supported mechanisms ([desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L156-L157)).

| Basis | Behavior | Use Case |
|-------|----------|----------|
| `'UNIT'` | Apply factor directly, ignore molecular weight | Same-phase mappings (gas-to-gas in mol/s, aerosol-to-aerosol in g/s) |
| `'MASS'` | Conserve mass across conversion | Particle-to-gas mappings where mass consistency matters |
| `'MOLE'` | Conserve moles across conversion | Gas-to-gas mappings between different compounds |

Sources: [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L151-L157), [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L51-L66)

## Emission Stream Types

DESID manages multiple emission source categories, each with distinct initialization and processing pathways.

```mermaid
graph TD
    subgraph "Offline Sources"
        GR[Gridded Emissions<br/>GR3D files]
        PT[Point Sources<br/>3D plume rise]
    end
    
    subgraph "Inline Sources"
        BIOG[BEIS Biogenic VOC]
        MEGAN[MEGAN Biogenic VOC]
        MGEM[Marine Gas Emissions]
        LTNG[Lightning NO]
        WBDUST[Wind-Blown Dust]
        SSEMIS[Sea Spray Aerosol]
        AERO[Aerosol Emissions]
    end
    
    subgraph "DESID Processing"
        READ[Read & Interpolate]
        SCALE[Apply Scaling Rules]
        CONV[Unit Conversion]
        SPLIT[Aerosol Mode Splitting]
    end
    
    GR --> READ
    PT --> READ
    BIOG --> SCALE
    MEGAN --> SCALE
    MGEM --> SCALE
    LTNG --> SCALE
    WBDUST --> SCALE
    SSEMIS --> SCALE
    AERO --> SCALE
    READ --> SCALE
    SCALE --> CONV
    CONV --> SPLIT
    SPLIT --> VDIFF
```

Online emission streams use reserved labels in scaling rules: `BIOG` (BEIS), `MIOG` (MEGAN), `MGEM` (marine gas), `LTNG` (lightning), `WBDUST` (wind-blown dust), and `SEASPRAY` (sea spray). These labels allow rules to target specific inline sources without requiring file-based stream definitions.

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L199-L241), [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L37-L43), [desid_util.F](CCTM/src/emis/emis/desid_util.F#L72-L91)

## Region-Based Scaling

DESID supports spatially varying emission scaling through gridded mask files. Regions are defined in the `Desid_RegionDef` namelist section and referenced by label in scaling rules.

### Region Definition Structure

| Field | Purpose | Example |
|-------|---------|---------|
| Region Label | Identifier used in scaling rules | `'KENTUCKY'`, `'WATER'`, `'NC'` |
| File Label | Environment variable pointing to mask file | `'CMAQ_MASKS'`, `'US_STATES'` |
| Variable on File | I/O API variable name within the mask file | `'OPEN'`, `'NC'`, `'SC'` |

The `'EVERYWHERE'` region is predefined and applies uniformly across the entire domain. The `'ALL'` keyword in the Region Label and Variable on File fields enables bulk loading of all variables from a mask file.

### Region Remainder Masks

When a large region contains active subset regions, DESID automatically computes a remainder mask representing the portion of the large region not covered by its subsets. This structure is managed through the `DESID_REG_RMDR_TYPE` defined in [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L85-L92).

Sources: [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L244-L270), [desid_vars.F](CCTM/src/emis/emis/desid_vars.F#L85-L92), [CMAQ_Control_DESID.nml](CCTM/src/emis/emis/CMAQ_Control_DESID.nml#L128-L135)

## Stream and Region Families

Families reduce rule complexity by grouping related streams or regions under a single identifier.

### Stream Families

Stream families aggregate multiple emission streams for unified rule application. Defined in the `Desid_StreamFam` section, they require setting `Desid_N_Stream_Fams` in the `Desid_StreamFamVars` namelist group.

```
StreamFamilyName(1)     = 'PT_SOURCES'
StreamFamilyMembers(1,1:3) = 'PT_NONEGU','PT_EGU','PT_OTHER'
```

The `'*'` prefix in diagnostic configurations expands a family into individual stream entries rather than computing a sum.

### Region Families

Region families group spatial regions for consolidated scaling rules. Defined in the `Desid_RegionFam` section with `Desid_N_Reg_Fams` controlling the family count.

```
RegionFamilyName(1)     = 'CAROLINAS'
RegionFamilyMembers(1,:) = 'NC','SC'
```

Sources: [CMAQ_Control_DESID.nml](CCTM/src/emis/emis/CMAQ_Control_DESID.nml#L149-L173), [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L325-L353)

## Aerosol Size Distribution Mapping

DESID translates bulk aerosol emission species into CMAQ's modal aerosol representation (Aitken, accumulation, and coarse modes). The mapping occurs through a three-step linkage: scaling rules specify phase/mode keywords, the `Desid_SizeDist` section maps these keywords to reference mode labels, and the reference labels resolve to size distribution parameters in `AERO_DATA.F`.

| Reference Mode | Split (Ait/Acc/Coarse) | Geometric Mean Diameter | Standard Deviation |
|----------------|------------------------|------------------------|-------------------|
| `FINE_REF` | 0.1 / 0.9 / 0.0 | 0.06μm / 0.28μm / 6.0μm | 1.7 / 1.7 / 2.2 |
| `COARSE_REF` | 0.0 / 0.0 / 1.0 | 0.06μm / 0.28μm / 6.0μm | 1.7 / 1.7 / 2.2 |
| `FINE_WBDUST` | 0.0 / 1.0 / 0.0 | 0.06μm / 1.391μm / 5.26μm | 1.7 / 2.0 / 2.0 |
| `FINE_SEASPRAY` | 0.0 / 1.0 / 0.0 | 0.06μm / 1.391μm / 5.26μm | 1.7 / 2.0 / 2.0 |
| `UNITY_REF` | 1.0 / 1.0 / 1.0 | 0.06μm / 0.28μm / 6.0μm | 1.7 / 1.7 / 2.2 |
| `ZERO_REF` | 0.0 / 0.0 / 0.0 | 0.06μm / 0.28μm / 6.0μm | 1.7 / 1.7 / 2.2 |

Sea spray size distribution parameters are computed dynamically at runtime and replace the static values shown above.

Sources: [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L175-L231), [CMAQ_Control_DESID.nml](CCTM/src/emis/emis/CMAQ_Control_DESID.nml#L85-L99)

## Diagnostic Output

DESID provides two complementary diagnostic pathways: comprehensive text-based summaries in processor logfiles and configurable gridded output files for selected species and streams.

### Logfile Diagnostics

During initialization and emission processing, DESID writes structured diagnostic information to the CMAQ log:
- Per-stream lists of unused emission species
- Complete inventory of applied scaling rules ordered by CMAQ species and mode
- Size distribution mode availability for each stream
- Stream-to-ISAM tag and DDM-3D sensitivity mappings when instrumented models are active

### Gridded Diagnostic Files

The `Desid_Diag` namelist section configures emission rate output files with three format options:

| Format | Output | Use Case |
|--------|--------|----------|
| `'COLSUM'` | Vertical column sum (2D) | Emission totals for surface analysis |
| `'LAYER1'` | Surface layer only (2D) | Near-surface emission patterns |
| `'3D'` | All vertical levels (3D) | Full vertical emission structure |

The `Desid_Diag_Streams_Nml` field accepts stream labels, family names, `'ALL'` (individual files per stream), or `'TOTAL'` (summed across all streams). The `Desid_Diag_Spec_Nml` field specifies species, with `'ALL'` exporting every available species.

Sources: [CMAQ_Control_DESID.nml](CCTM/src/emis/emis/CMAQ_Control_DESID.nml#L176-L239), [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L361-L399), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L290-L378)

## Integration with Instrumented Models

DESID provides emission stream mappings for CMAQ's instrumented analysis models. When compiled with `isam` or `sens` preprocessor flags, DESID establishes the connections between emission streams and ISAM source tags or DDM-3D sensitivity parameters during initialization.

```mermaid
graph LR
    subgraph "DESID Initialization"
        MAP_ISAM[Map Streams → ISAM Tags]
        MAP_DDM[Map Streams → DDM Parameters]
    end
    
    subgraph "ISAM Integration"
        SA[SA_VDEMIS_DIFF<br/>Source-apportioned emissions]
        TAG[STREAM_TO_TAG mapping]
        RGN[ISAMRGN geographic mapping]
    end
    
    subgraph "DDM-3D Integration"
        SV[SVDEMIS_DIFF<br/>Sensitivity emissions]
        SENS[STREAM_TO_SENS mapping]
    end
    
    MAP_ISAM --> TAG
    MAP_ISAM --> RGN
    TAG --> SA
    MAP_DDM --> SENS
    SENS --> SV
```

The `STREAM_TO_TAG` array maps each emission stream to its associated ISAM tags, while `ISAMRGN` maps geographic regions for spatially resolved source apportionment. For DDM-3D, `STREAM_TO_SENS` connects emission streams to sensitivity perturbation parameters.

Sources: [desid_module.F](CCTM/src/emis/emis/desid_module.F#L476-L597), [desid_module.F](CCTM/src/emis/emis/desid_module.F#L599-L620), [Integrated Source Apportionment Method (ISAM)](22-integrated-source-apportionment-method-isam), [Decoupled Direct Method (DDM-3D)](23-decoupled-direct-method-ddm-3d)

## Common Configuration Patterns

The following patterns address frequent emission manipulation requirements through DESID rule configurations.

### Zero Out All Emissions

Using the overwrite operator with a zero scale factor disables all emissions across all streams:

```
'EVERYWHERE', 'All', 'All', 'All', 'All', 0.0, 'UNIT', 'o',
```

### Scale a Single Stream

Multiplying all emissions from one stream by a factor uses the multiply operator:

```
'EVERYWHERE', 'MOBILE', 'All', 'All', 'All', 2.0, 'UNIT', 'm',
```

### Target Gas or Aerosol Phase Only

The Phase/Mode field enables phase-specific scaling without affecting other phases:

```
'EVERYWHERE', 'All', 'All', 'All', 'GAS', 0.66, 'UNIT', 'm',
'EVERYWHERE', 'All', 'All', 'All', 'AERO', 3.0, 'UNIT', 'm',
```

### Volatility-Based POA Partitioning

Primary organic aerosol emissions can be distributed across volatility bins by mapping POC and PNCOM surrogates to gas-phase VBS species and particle-phase POA species:

```
'EVERYWHERE', 'ALL', 'POC', 'VLVPO1', 'GAS', 0.0, 'MASS', 'a',
'EVERYWHERE', 'ALL', 'POC', 'VSVPO1', 'GAS', 0.045, 'MASS', 'a',
'EVERYWHERE', 'ALL', 'POC', 'ALVPO1', 'FINE', 0.09, 'MASS', 'a',
```

Sources: [CMAQ_UG_tutorial_emissions.md](DOCS/Users_Guide/Tutorials/CMAQ_UG_tutorial_emissions.md#L42-L85), [CMAQ_UG_appendixB_emissions_control.md](DOCS/Users_Guide/Appendix/CMAQ_UG_appendixB_emissions_control.md#L86-L117)

## Related Pages

- [Inline Emissions Processing](28-inline-emissions-processing) — Overview of inline emission source calculation (BEIS, MEGAN, lightning, marine gas)
- [Biogenic, Lightning, and Marine Emissions](29-biogenic-lightning-and-marine-emissions) — Detailed documentation of individual inline emission modules
- [Integrated Source Apportionment Method (ISAM)](22-integrated-source-apportionment-method-isam) — Source-tagged emission tracking using DESID stream mappings
- [Decoupled Direct Method (DDM-3D)](23-decoupled-direct-method-ddm-3d) — Sensitivity analysis with DESID emission perturbation support