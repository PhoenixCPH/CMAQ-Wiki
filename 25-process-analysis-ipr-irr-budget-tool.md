Process Analysis (PA) in CMAQ provides three complementary diagnostic frameworks for decomposing modeled pollutant concentrations into their constituent physical and chemical contributions. Rather than examining only the net concentration change — which conflates competing production and loss pathways — PA isolates the throughput of each individual process, enabling quantitative attribution of model behavior. This page explains the architecture of Integrated Process Rates (IPR), Integrated Reaction Rates (IRR), and the Budget Reporting Tool, covering their mathematical foundations, implementation structure, and operational configuration.

## Conceptual Architecture

The Process Analysis system operates on a fundamental principle: every operator that modifies species concentrations in the CMAQ continuity equation can be tracked independently. The continuity equation for species *i* takes the form:

∂Cᵢ/∂t = Transport + Emissions + Chemistry + Deposition + Clouds + Aerosol Processes

Each term on the right-hand side is a differential operator solved sequentially within the science process loop. PA captures the integrated effect of each operator over the model synchronization time step, storing these contributions in dedicated accumulator arrays. The three diagnostic tools differ in granularity and scope.

```mermaid
flowchart TD
    A[PA_INIT<br/>Open IPR/IRR files<br/>Initialize arrays] --> B[PA_READ<br/>Parse PACM_INFILE<br/>Configure families/cycles]
    B --> C[PA_SETUP_IPR<br/>Map species to processes<br/>Build output descriptors]
    B --> D[PA_SETUP_IRR<br/>Parse reaction equations<br/>Build coefficient arrays]
    
    E[SCIPROC Loop] --> F[PA_UPDATE_PROC<br/>Accumulate DELC arrays]
    E --> G[PA_IRR_MODULE<br/>Integrate reaction rates<br/>during CHEM solver]
    
    F --> H[PA_OUTPUT<br/>Write IPR/IRR netCDF<br/>at output timestep]
    G --> H
    
    I[BUDGET_INIT<br/>Allocate mass arrays<br/>Open text file] --> J[STORE_BUDGET<br/>Convert ppm→kg<br/>Track boundary fluxes]
    J --> K[WRITE_BUDGET<br/>Sum domain totals<br/>Write TSV row]
    
    style A fill:#e1f5fe
    style B fill:#e1f5fe
    style C fill:#e1f5fe
    style D fill:#e1f5fe
    style E fill:#fff3e0
    style F fill:#fff3e0
    style G fill:#fff3e0
    style H fill:#f3e5f5
    style I fill:#e8f5e9
    style J fill:#e8f5e9
    style K fill:#f3e5f5
```

The diagram above reveals two distinct execution paths. IPR and IRR share the initialization phase (reading PACM_INFILE, building lookup tables) but diverge during the science process loop — IPR accumulates concentration differences between process stages, while IRR integrates reaction rates within the chemistry solver. The Budget Tool follows a separate but parallel path, converting concentrations to absolute mass units (kilograms) and tracking inter-grid-cell transport across domain boundaries.

Sources: [CCTM/src/procan/pa/pa_init.F](CCTM/src/procan/pa/pa_init.F#L1-L80), [CCTM/src/procan/pa/pa_read.F](CCTM/src/procan/pa/pa_read.F#L75-L100), [CCTM/src/driver/sciproc.F](CCTM/src/driver/sciproc.F#L234-L329), [CCTM/src/driver/driver.F](CCTM/src/driver/driver.F#L773-L904)

## Integrated Process Rates (IPR)

IPR quantifies the net concentration change attributable to each physical or chemical process for specified species. The fundamental unit is concentration (ppm for gases, µg/m³ for aerosols) accumulated over the synchronization time step. The architecture centers on the `DELC` accumulator array, which receives contributions from each science module as it completes its computation.

### Process Taxonomy

The system recognizes fourteen distinct process operators, each identified by a fixed integer constant in [PA_DEFN.F](CCTM/src/procan/pa/PA_DEFN.F#L52-L68):

| Process Code | Identifier | Physical Meaning | Accumulated By |
|---|---|---|---|
| 1 | XADV | Horizontal advection (x-direction) | `PA_UPDATE_HADV` |
| 2 | YADV | Horizontal advection (y-direction) | `PA_UPDATE_HADV` |
| 3 | ZADV | Vertical advection | `PA_UPDATE_PROC` |
| 4 | HDIF | Horizontal diffusion | `PA_UPDATE_PROC` |
| 5 | VDIF | Vertical diffusion | `PA_UPDATE_PROC` (vdiffproc) |
| 6 | EMIS | Inline emissions | `PA_UPDATE_PROC` (emis module) |
| 7 | DDEP | Dry deposition | `PA_UPDATE_PROC` |
| 8 | PVO3 | Stratospheric O₃ exchange | `PA_UPDATE_PROC` |
| 9 | CLDS | Cloud processes + aqueous chemistry | `PA_UPDATE_PROC` |
| 10 | CHEM | Net gas-phase chemistry | `PA_UPDATE_PROC` |
| 11 | COND | Aerosol condensation | `PA_UPDATE_AERO` |
| 12 | COAG | Aerosol coagulation | `PA_UPDATE_AERO` |
| 13 | NPF | New particle formation | `PA_UPDATE_AERO` |
| 14 | GROW | Aerosol growth (renaming) | `PA_UPDATE_AERO` |

Composite processes are defined by summation: HADV = XADV + YADV, MADV = XADV + YADV + ZADV, TDIF = HDIF + VDIF, TRNM = sum of all five transport operators, and AERO = COND + COAG + NPF + GROW. These composite definitions are resolved during [output construction](CCTM/src/procan/pa/pa_setup_ipr.F#L80-L200).

### Accumulation Mechanism

The accumulation logic in [PA_UPDATE_PROC](CCTM/src/procan/pa/pa_update.F#L202-L350) operates on a concentration-difference principle. At each process boundary, the routine computes:

```
DELC(species, process, cell) = [CGRID_after_process - CSAV] × conversion_factors
```

where `CSAV` holds the concentration field at the previous process boundary. The critical sequence in `sciproc.F` ensures proper accounting: `PA_UPDATE_PROC(IPR_VDIF)` is called first to save the initial concentration state, then after each subsequent process (ZADV, HADV, HDIF, CLDS, CHEM, PVO3, AERO), the routine is called again with the appropriate process ID to compute the differential.

The coupling/decoupling mechanism — controlled by the `LCOUPLE` flag — handles the transformation between coupled physical space and decoupled computational space used by certain transport solvers. When processes operate in decoupled space, `COUPLE_PA` transforms the concentration fields before differential computation, ensuring that IPR values reflect physically meaningful concentration changes rather than numerical artifacts of the solver transformation.

Sources: [CCTM/src/procan/pa/PA_DEFN.F](CCTM/src/procan/pa/PA_DEFN.F#L52-L68), [CCTM/src/procan/pa/pa_setup_ipr.F](CCTM/src/procan/pa/pa_setup_ipr.F#L80-L160), [CCTM/src/procan/pa/pa_update.F](CCTM/src/procan/pa/pa_update.F#L200-L350), [CCTM/src/driver/sciproc.F](CCTM/src/driver/sciproc.F#L234-L329)

## Integrated Reaction Rates (IRR)

IRR operates at a finer granularity than IPR, decomposing the CHEM process into contributions from individual chemical reactions or user-defined combinations thereof. Where IPR reports the net chemical change for a species, IRR reports the throughput of specific reaction pathways, enabling mechanistic diagnosis of chemical regime behavior.

### Mathematical Foundation

The IRR computation is embedded within the chemistry solver through the [PA_IRR_MODULE](CCTM/src/procan/pa/PA_IRR_module.F#L1-L50). For each reaction *r* with rate coefficient *kᵣ* and reactant concentrations [S₁], [S₂], ..., the instantaneous reaction rate is:

```
Rᵣ = kᵣ × [S₁]^n₁ × [S₂]^n₂ × ...
```

The module maintains running accumulators `INTRXN(cell, reaction)` that integrate these rates over the chemistry sub-stepping interval:

```
INTRXN = Σ(Rᵣ × Δt_substep)
```

The integration occurs at every chemistry sub-step within the ODE solver, not just at the synchronization time step boundary. This is essential because reaction rates vary non-linearly with concentration as the solver advances through sub-steps, and the accumulated integral captures the true chemical throughput.

### Configuration Operators

IRR output equations are constructed from six operator types, parsed from the PACM_INFILE by [pa_getirrout.F](CCTM/src/procan/pa/pa_getirrout.F):

| Operator | Syntax | Computation |
|---|---|---|
| PROD | `PROD[X]` | Sum of throughput for all reactions producing species X |
| PROD | `PROD[X] FROM [Y]` | Production of X limited to reactions consuming Y |
| NETP | `NETP[X]` | Production of X, only from reactions with net production > 0 |
| LOSS | `LOSS[X]` | Sum of throughput for all reactions consuming species X |
| LOSS | `LOSS[X] AND [Y]` | Loss of X limited to reactions also consuming Y |
| NETL | `NETL[X]` | Loss of X, only from reactions with net loss > 0 |
| NET | `NET[X]` | Production minus loss for all reactions involving X |
| CYCLE | `cyc[POSONLY]` | Net impact of a pre-defined cycle, optionally filtered by sign |

Coefficient scaling is supported: `2.0*<R1> + <R2>` multiplies reaction R1's throughput by 2 before summing with R2. This is essential for reactions producing multiple moles of a product or for computing quantities like odd oxygen production where stoichiometric factors matter.

### Two-Level Computation Strategy

The IRR module employs a two-level architecture to handle complex user expressions efficiently. "Temporary" IRRs are intermediate quantities computed during the chemistry integration — for example, the result of a `PROD[X] FROM [Y]` operator that must be evaluated before it can be combined with other terms. The arrays `TEMPTERMS`, `TEMPRXN`, and `TEMPCOEF` store these intermediate computations, while `IRRRXN`, `IRRCOEF`, and `IRRSTEP` hold the final output variable assembly.

The `LINTRXN` flag array [PA_IRR_MODULE](CCTM/src/procan/pa/PA_IRR_module.F#L100-L140) determines which reactions require rate tracking. In FULL mode (`IRRTYPE = FULL`), every reaction in the mechanism is tracked. In PARTIAL mode, only reactions explicitly referenced in the PACM_INFILE equations are flagged, reducing memory and computational overhead. The flag is set during initialization by scanning `TEMPRXN` and `IRRRXN` arrays, then the chemistry solver only computes rates for flagged reactions.

Sources: [CCTM/src/procan/pa/PA_IRR_module.F](CCTM/src/procan/pa/PA_IRR_module.F#L40-L140), [CCTM/src/procan/pa/PA_VARS.F](CCTM/src/procan/pa/PA_VARS.F#L35-L60), [CCTM/src/procan/pa/pa_setup_irr.F](CCTM/src/procan/pa/pa_setup_irr.F#L1-L50)

## Budget Reporting Tool

The Budget Tool provides a domain-integrated mass balance perspective fundamentally different from the gridded output of IPR and IRR. Where IPR reports concentration change per grid cell in model units, the Budget Tool converts all quantities to absolute mass (kilograms for gases and aerosol mass, particle counts for aerosol number, square meters for aerosol surface area) and reports domain-wide totals including boundary flux tracking.

### Mass Conversion Architecture

The conversion from model concentration units to absolute mass occurs in [STORE_BUDGET](CCTM/src/procan/pa/budget_defn.F#L310-L420). The transformation accounts for three distinct variable classes:

**Gas species** (ppm → kg): The conversion requires air density, molecular weight, and cell volume:
```
mass_kg = concentration_ppm × (density / MW_air) × 10⁻⁶ × MW_species × cell_volume
```

**Aerosol mass species** (µg/m³ → kg):
```
mass_kg = concentration_ugm3 × 10⁻⁹ × cell_volume
```

**Aerosol number/surface area** (N/m³ → N, m²/m³ → m²):
```
total_N = concentration_N_m3 × cell_volume
total_m2 = concentration_m2_m3 × cell_volume
```

The cell volume calculation accounts for the map scale factor Jacobian transformation used in CMAQ's grid projection. On non-MPAS grids, `CELLVOL = (XCELL_GD × YCELL_GD) × layer_thickness / MSFX²`, where MSFX is the map scale factor that varies with grid position in projected coordinate systems.

### Boundary Flux Tracking

The Budget Tool uniquely tracks mass transport across the four domain boundaries (west, east, south, north), distinguishing inflow from outflow. The arrays `F_WEST_IN`, `F_WEST_OUT`, `F_EAST_IN`, `F_EAST_OUT`, `F_SOUTH_IN`, `F_SOUTH_OUT`, `F_NORTH_IN`, and `F_NORTH_OUT` [budget_defn.F](CCTM/src/procan/pa/budget_defn.F#L123-L130) accumulate these fluxes during horizontal advection operations. When advection moves mass across a boundary cell edge into the domain, it is recorded as inflow; mass advected out of the domain is recorded as outflow. This enables computation of net boundary transport:

```
Net Boundary Flux = Σ(inflows) - Σ(outflows)
```

The boundary flux data appears in the output as `WEST_IN`, `WEST_OUT`, `EAST_IN`, `EAST_OUT`, `SOUTH_IN`, `SOUTH_OUT`, `NORTH_IN`, `NORTH_OUT` columns. Combined with the process-specific columns (ZADV, HDIF, VDIF, EMIS, DDEP, CLDS, CHEM, PVO3, COND, COAG, NPF, GROW), the Budget Tool produces a complete mass balance that can be checked against the total abundance change:

```
ΔM = M_final - M_initial = Σ(processes) + Σ(boundary fluxes) + residual
```

A small residual indicates mass conservation within numerical precision; a large residual signals either a bug in process accounting or numerical diffusion from the transport solver.

Sources: [CCTM/src/procan/pa/budget_defn.F](CCTM/src/procan/pa/budget_defn.F#L310-L420), [CCTM/src/procan/pa/budget_defn.F](CCTM/src/procan/pa/budget_defn.F#L120-L145), [CCTM/src/procan/pa/budget_defn.F](CCTM/src/procan/pa/budget_defn.F#L480-L490)

## Configuration and Activation

Process Analysis requires two independent configuration paths: environment variables for IPR/IRR activation, and namelist input for the Budget Tool.

### IPR/IRR Activation

The system is activated by setting `CTM_PROCAN` to `Y` in the run script. This triggers `PA_INIT` during model initialization, which reads the `PACM_INFILE` (or fallback `pa.inp`) through the [PA_READ](CCTM/src/procan/pa/pa_read.F#L80-L100) subroutine. The input file defines species families, reaction cycles, and output equations.

Two environment variables control subdomain selection, reducing output file size by limiting PA computation to a spatial window:

| Variable | Format | Purpose |
|---|---|---|
| `PA_BCOL_ECOL` | `start end` | Column range (x-direction) |
| `PA_BROW_EROW` | `start end` | Row range (y-direction) |
| `PA_BLEV_ELEV` | `start end` | Vertical level range |

Output file names are specified via `CTM_IPR_1`, `CTM_IPR_2`, `CTM_IPR_3` for IPR and `CTM_IRR_1`, `CTM_IRR_2`, `CTM_IRR_3` for IRR. The system distributes variables across files at a maximum of `MXVARS3` variables per file (typically 32), so the number of files needed is `ceil(NIPRVAR / MXVARS3)`.

### Budget Tool Activation

The Budget Tool is controlled through the `&Budget_Options` namelist section in the `CMAQ_Control_Misc.nml` file, parsed by [DESID_READ_NAMELIST](CCTM/src/cio/centralized_io_module.F#L2269-L2340):

```fortran
&Budget_Options
    Budget_Diag = .TRUE.
    BudgetVariables = 'O3', 'NOX', 'ASO4', 'AECI', '*ALL'
/
```

Setting `Budget_Diag = .TRUE.` activates the Budget Tool. The `BudgetVariables` array accepts species names (e.g., `'O3'`, `'ASO4I'`), family names defined in `&Chemical_FamVars` (e.g., `'NOX'`), and the special token `'*ALL'` to output every species. When an aerosol species name is given without a mode suffix (e.g., `'ASO4'` instead of `'ASO4I'`, `'ASO4J'`, `'ASO4K'`), the tool automatically sums across all aerosol modes.

The output file name is set via `CTM_BUDGET` in the run script, defaulting to `CCTM_BUDGET_<scenario>.txt` in the output directory. Each output timestep (typically hourly) appends one tab-separated row containing the species name, timestamps, mass burden change, boundary fluxes, process contributions, and a residual term.

Sources: [CCTM/src/procan/pa/pa_read.F](CCTM/src/procan/pa/pa_read.F#L85-L95), [CCTM/src/cio/centralized_io_module.F](CCTM/src/cio/centralized_io_module.F#L2269-L2340), [CCTM/src/procan/pa/budget_defn.F](CCTM/src/procan/pa/budget_defn.F#L155-L170), [CCTM/src/driver/driver.F](CCTM/src/driver/driver.F#L770-L775)

## Module Interactions

The Process Analysis system spans multiple source directories, with integration points in the science process loop, chemistry solver, and horizontal advection modules.

```mermaid
graph LR
    subgraph Driver
        A[driver.F] --> B[sciproc.F]
    end
    
    subgraph ProcessAnalysis
        C[PA_DEFN.F] -. control flags .-> B
        D[PA_UPDATE] -. accumulate .-> B
        E[PA_IRR_MODULE] -. integrate .-> F[CHEM solver]
        G[budget_defn.F] -. store .-> B
    end
    
    subgraph Transport
        H[x_ppm.F] -. HADV flux .-> D
        I[y_ppm.F] -. HADV flux .-> D
        J[hppm.F] -. HADV flux .-> G
        K[vdiffproc.F] -. VDIF .-> D
    end
    
    subgraph Aerosol
        L[sciproc.F] -. AERO .-> D
    end
    
    subgraph Output
        M[pa_output.F] -. netCDF .-> N[IPR/IRR files]
        G -. TSV .-> O[Budget file]
    end
    
    B --> D
    B --> E
    B --> G
    F --> E
    B --> M
```

The diagram illustrates how PA_UPDATE is called from sciproc.F at each process boundary, while PA_IRR_MODULE is called from within the chemistry solver at each sub-step. The Budget Tool's STORE_BUDGET is called from PA_UPDATE_PROC, but also receives direct contributions from the PPM advection modules (x_ppm.F, y_ppm.F, hppm.F) for boundary flux tracking — these modules check `BUDGET_DIAG` and set `BUDGET_HPPM = .TRUE.` to activate boundary flux accumulation.

Sources: [CCTM/src/driver/sciproc.F](CCTM/src/driver/sciproc.F#L70-L80), [CCTM/src/hadv/ppm/x_ppm.F](CCTM/src/hadv/ppm/x_ppm.F#L53-L55), [CCTM/src/hadv/ppm/y_ppm.F](CCTM/src/hadv/ppm/y_ppm.F#L54-L56), [CCTM/src/hadv/ppm/hppm.F](CCTM/src/hadv/ppm/hppm.F#L135-L137), [CCTM/src/vdiff/acm2_m3dry/vdiffproc.F](CCTM/src/vdiff/acm2_m3dry/vdiffproc.F#L103-L105)

## Postprocessing and Analysis

The gridded IPR and IRR output files are in I/O API netCDF format with the same spatial structure as CMAQ concentration files. This enables direct use of standard CMAQ postprocessing utilities:

- **combine**: Merges daily IPR/IRR files into multi-day datasets, with options to match vertical layer definitions or density with concentration files
- **m3tproc**: Sums process throughput across multiple days or time periods
- **vertot**: Vertically integrates process rates across specified layer ranges (e.g., planetary boundary layer)
- **VERDI**: Visualizes spatial heterogeneity in process contributions through contour and vector plots

The Budget Tool output is a tab-separated text file that can be analyzed directly in spreadsheet software, Python (pandas), or R. The tabular format includes timestamp columns (`T_START`, `T_FINAL`, `T_DELTA` in hours), mass burden columns (`M_START`, `M_FINAL`, `M_DELTA` in kg), eight boundary flux columns, twelve process contribution columns, and a residual column for mass balance verification.

For further details on running CMAQ with Process Analysis enabled, consult the [Execution Scripts and Runtime Parameters](8-execution-scripts-and-runtime-parameters) page. To understand how IRR and ISAM complement each other for source attribution, see the [Integrated Source Apportionment Method (ISAM)](22-integrated-source-apportionment-method-isam) page.