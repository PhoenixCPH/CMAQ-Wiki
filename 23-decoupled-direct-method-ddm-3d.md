The Decoupled Direct Method in Three Dimensions (DDM-3D) is CMAQ's native sensitivity analysis engine. It propagates first- and second-order derivatives of model outputs with respect to user-defined parameters — emissions, initial conditions, boundary conditions, reaction rate constants, and potential vorticity — through every science module in the chemistry-transport system. Unlike brute-force brute-force perturbation methods, DDM-3D solves the **sensitivity equations directly** alongside the concentration equations, yielding mathematically exact gradients at a computational cost that scales linearly with the number of sensitivity parameters.

Sources: [DDM3D_DEFN.F](CCTM/src/ddm3d/DDM3D_DEFN.F#L1-L50), [CMAQ_UG_ch10_HDDM-3D.md](DOCS/Users_Guide/CMAQ_UG_ch10_HDDM-3D.md#L1-L30)

## Mathematical Foundation

DDM-3D is built on the direct differentiation of the governing atmospheric chemistry-transport equation. For a species concentration vector **C** evolving according to:

**dC/dt** = **F**(**C**, **p**)

where **p** is a vector of model parameters, the first-order sensitivity **S** = ∂**C**/∂**p** satisfies:

**dS/dt** = (∂**F**/∂**C**) · **S** + ∂**F**/∂**p**

The Jacobian matrix **J** = ∂**F**/∂**C** is identical to the one used by the base chemistry solver; the term ∂**F**/∂**p** is the parameter forcing. This linear system is solved at each chemistry time step using LU decomposition of the implicit matrix **A** = **I** − ½Δt·**J** (for the trapezoidal integration scheme). Second-order sensitivities **H** = ∂²**C**/∂**p**ᵢ∂**p**ⱼ obey a similar equation with an additional quadratic coupling term involving products of first-order sensitivities.

Sources: [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L310-L360), [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L400-L470)

## Architecture Overview

DDM-3D is conditionally compiled into the CCTM via the `-Dsens` preprocessor flag. When active, sensitivity state arrays are allocated alongside the standard concentration grid, and every physics/chemistry module executes a parallel sensitivity update pass.

```mermaid
flowchart TD
    A["driver.F: INIT_DDM3D"] --> B["DDM3D_DEFN: Allocate SENGRID NPMAX parameters"]
    B --> C["sinput.F: Parse SEN_INPUT control file"]
    C --> D["Main Time-Step Loop"]
    
    D --> E["Transport Modules hadv/vdiff"]
    E --> F["Update SENGRID with advection/diffusion sensitivities"]
    
    D --> G["Gas Chemistry Solver hrdriver"]
    G --> H["DDM3D_CHEM: SOLVE_DDM3D_CHEM"]
    H --> I["MECHANISM_FUNCTIONS: EVALUATE_F_JAC_MECH"]
    I --> J["Build Jacobian J = dF/dC"]
    J --> K["LU decompose A = I - 0.5*dt*J"]
    K --> L["Solve A·S = RHS for each parameter NP"]
    L --> M["Write SENGRID C,R,L,NP,S"]
    
    D --> N["Aerosol Module AEROPROC"]
    N --> O["aero_sens_driver: AERO_SENS"]
    O --> P["aero_sens_calc1/2: ISORROPIA sensitivities"]
    
    D --> Q["Cloud/AqChem Module"]
    Q --> R["AQCHEM_DDM3D: aqueous sensitivity"]
    
    D --> S["WR_SENGRID / OPASENS / WR_ASENS"]
    S --> T["Output: SENGRID, ASENS, SENDDEP, SENWDEP"]
```

The central data structure is `SENGRID(C,R,L,NP,S)` — a five-dimensional array holding sensitivity values for each grid cell `(C,R,L)`, sensitivity parameter `NP` (1 to NPMAX), and species `S`. This array is updated in lock-step with the concentration grid `CGRID`.

Sources: [DDM3D_DEFN.F](CCTM/src/ddm3d/DDM3D_DEFN.F#L45-L47), [driver.F](CCTM/src/driver/driver.F#L521-L522), [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L138-L145)

## Module Inventory

The DDM-3D codebase comprises 18 source files organized into four functional layers:

| Layer | Source File | Responsibility |
|---|---|---|
| **Definition** | [DDM3D_DEFN.F](CCTM/src/ddm3d/DDM3D_DEFN.F#L1-L150) | Central module: declares SENGRID, IPT, IPARM, IAMOUNT, ILAYER, IRXN, SEN_PAR, and all configuration flags (DDM3D_RST, DDM3D_BCS, DDM3D_HIGH). Allocates arrays from environment variable CTM_NPMAX. |
| **Definition** | [S_PCGRID_DEFN.F](CCTM/src/ddm3d/S_PCGRID_DEFN.F) | Defines the persistent computational grid S_PCGRID that SENGRID points into. |
| **Input** | [sinput.F](CCTM/src/ddm3d/sinput.F#L1-L100) | Parses the SEN_INPUT control file: maps sensitivity names to types (IPT=1..6), species indices (IPARM), reaction numbers (IRXN), temporal windows (IDATE/ITIME), and spatial regions (IREGION). |
| **Gas Chemistry** | [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L1-L60) | SOLVE_DDM3D_CHEM: the core solver. Evaluates the Jacobian via MECHANISM_FUNCTIONS, constructs the RHS vector from current sensitivities and parameter forcing, performs LU decomposition via s_lu.F, and solves for updated sensitivities. |
| **Gas Chemistry** | [MECHANISM_FUNCTIONS.F](CCTM/src/ddm3d/MECHANISM_FUNCTIONS.F#L1-L80) | Builds the mechanism-level Jacobian matrix and species rate-of-change vectors. Manages species reordering for sparse LU efficiency (JOLD2NEW/JNEW2OLD mappings). |
| **Gas Chemistry** | [s_lu.F](CCTM/src/ddm3d/s_lu.F#L1-L60) | LINPACK-style LU decomposition (SGEFA/SGESL) and condition number estimation (SGECO). |
| **Aerosol** | [AERO_DDM3D.F](CCTM/src/ddm3d/AERO_DDM3D.F) | Initializes aerosol sensitivity storage (s_aerospc_conc, s_precursor_conc). |
| **Aerosol** | [aero_sens_driver.F](CCTM/src/ddm3d/aero_sens_driver.F#L1-L80) | AERO_SENS: propagates sensitivities through ISORROPIA thermodynamic equilibrium. Calls aero_sens_calc1 (1st order) and aero_sens_calc2 (2nd order, currently disabled). |
| **Aerosol** | [aero_sens_calc1.F](CCTM/src/ddm3d/aero_sens_calc1.F) | First-order aerosol partitioning sensitivity solver. |
| **Aerosol** | [aero_sens_calc2.F](CCTM/src/ddm3d/aero_sens_calc2.F) | Second-order aerosol partitioning sensitivity solver (HDDM). |
| **Output** | [wr_sengrid.F](CCTM/src/ddm3d/wr_sengrid.F#L1-L60) | Writes the instantaneous SENGRID state to the CTM_SENS_1 restart file. |
| **Output** | [opasens.F](CCTM/src/ddm3d/opasens.F#L1-L60) | Opens and writes the ASENS time-averaged sensitivity output file (analog of ACONC). |
| **Output** | [wr_asens.F](CCTM/src/ddm3d/wr_asens.F) | Accumulates and writes aerosol sensitivity averages. |
| **Output** | [load_sengrid.F](CCTM/src/ddm3d/load_sengrid.F) | Reads SENGRID from restart file for simulation continuation. |

Sources: [DDM3D_DEFN.F](CCTM/src/ddm3d/DDM3D_DEFN.F#L1-L50), [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L1-L30), [aero_sens_driver.F](CCTM/src/ddm3d/aero_sens_driver.F#L1-L50)

## Sensitivity Parameter Types

DDM-3D classifies sensitivity parameters through the `IPT` integer array, which encodes six distinct types:

| IPT | Type | SEN_INPUT Keyword | Forcing Term ∂F/∂p |
|---|---|---|---|
| 1 | Initial Conditions | `ICON` | SENGRID initialized from ICON file perturbation |
| 2 | Boundary Conditions | `BCON` | SENGRID updated at domain boundaries from BCON sensitivities |
| 3 | Emissions | `EMIS` | Additive source term SVDEMIS × Δt per grid cell, species, and layer |
| 4 | Higher-Order (2nd) | `HIGH` | Quadratic coupling: J·H + Σ(∂²F/∂Cᵢ∂Cⱼ)·Sᵢ·Sⱼ |
| 5 | Reaction Rate | `RATE` | Modifies rate constants: ∂F/∂k = (∂F/∂rate) · rate/k |
| 6 | Potential Vorticity | `PVO3` | Domain-wide stratospheric ozone incursion sensitivity |

The `IPARM` matrix maps each parameter to specific species (for ICON/BCON/EMIS) or reactions (for RATE). Temporal filtering via `IDATE`/`ITIME` and spatial filtering via `IREGION` allow fine-grained parameter scoping.

Sources: [DDM3D_DEFN.F](CCTM/src/ddm3d/DDM3D_DEFN.F#L17-L30), [sinput.F](CCTM/src/ddm3d/sinput.F#L145-L250)

## Gas-Phase Chemistry Solver Integration

Within each gas-chemistry solver driver (EBI, Rosenbrock, SMVGear), DDM-3D hooks in after the base concentration update completes. The integration sequence is:

1. **Rate constant capture**: The solver's rate constants `RKI(RXN)` are copied to `SRK(RXN)` for first-order use. For second-order, `SRK2` is set to zero for reactions involved in the first-order parameter and to `RKI` otherwise.

2. **Mechanism Jacobian evaluation**: `EVALUATE_F_JAC_MECH(YCDDM, SRK, PDT)` computes ∂**F**/∂**C** using the current mid-step concentrations and rate constants.

3. **Matrix construction**: `A(I,J) = -0.5·Δt·PDT(I,J)` with diagonal `A(I,I) += 1.0`. The same matrix `A` is shared across all NPMAX parameters.

4. **LU decomposition**: `SGEFA(A)` factors the matrix once per grid cell.

5. **RHS assembly and solve**: For each parameter NP, the right-hand side vector `PRD` is assembled from `A1·SOLD` (the explicit contribution from the previous half-step) plus any rate-constant forcing `PRD_RATE`. Then `SGESL(A, PRD)` solves the linear system.

6. **Result write-back**: `SENGRID(C,R,L,NP,S)` is updated with the new sensitivity values.

For second-order sensitivities (IPT=4), an additional Jacobian evaluation is performed with `SMIDJAC` (the mid-step first-order sensitivities) as the "concentration" vector, producing the coupling term `PDT2` that multiplies the first-order sensitivities of the paired parameter.

Sources: [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L250-L350), [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L400-L500), [hrdriver.F](CCTM/src/gas/ebi_cb6r5_ae7_aq/hrdriver.F#L477-L495)

## Species Reordering for Sparse LU Efficiency

A critical performance optimization introduced in CMAQv5.4 reorders the chemistry species before Jacobian construction. The algorithm counts non-zero partial derivatives per species row in the Jacobian and sorts species in descending order of coupling density. This transforms the Jacobian toward lower-triangular form, reducing fill-in during LU decomposition by 15–35% depending on the mechanism.

The reordering is managed by `JOLD2NEW` and `JNEW2OLD` index arrays in MECHANISM_FUNCTIONS, and the reaction species indices `ISPECIES_REACTION` are remapped accordingly. When the chemistry solver (EBI or Rosenbrock) already performs its own reordering, DDM-3D adopts the solver's mapping via `OLD2NEW`/`NEW2OLD` arguments.

Sources: [DDM3D_CHEM.F](CCTM/src/ddm3d/DDM3D_CHEM.F#L200-L250), [MECHANISM_FUNCTIONS.F](CCTM/src/ddm3d/MECHANISM_FUNCTIONS.F#L100-L200)

## Output Files

DDM-3D produces four output file families, each with a base-model analog:

| DDM-3D File | I/O API Name | Content | Base Analog |
|---|---|---|---|
| ASENS | `A_SENS_1` | Time-averaged sensitivity fields (hourly). Variable names: `<SPEC>_<PAR>` (e.g., `O3_ES2`). | ACONC |
| SENGRID | `CTM_SENS_1` | Instantaneous sensitivity state at sync-timestep boundary. Used for restart/continuation. | CGRID |
| SENDDEP | `CTM_SENDDEP` | Sensitivity of dry deposition fluxes. | DRYDEP |
| SENWDEP | `CTM_SENWDEP` | Sensitivity of wet deposition concentrations. | WETDEP1 |

The `opasens.F` subroutine handles ASENS output, naming conventionally as `<species_12char>_<3char_param>`. Gas-phase species carry units of ppmV; aerosol species carry μg/m³ (or m⁻³ for number concentration, m²/m³ for surface area).

Sources: [opasens.F](CCTM/src/ddm3d/opasens.F#L80-L140), [wr_sengrid.F](CCTM/src/ddm3d/wr_sengrid.F#L80-L150)

## Build and Runtime Configuration

DDM-3D is activated by two independent switches:

**Build-time** (in `bldit_cctm.csh`):
```csh
set DDM3D_CCTM    # Compiles CCTM with -Dsens preprocessor flag
set DepMod = m3dry  # Required: DDM-3D is NOT compatible with STAGE deposition
```

**Runtime** (in `run_cctm.csh`):

| Environment Variable | Type | Description |
|---|---|---|
| `CTM_DDM3D` | Y/N | Enables DDM-3D in the run script |
| `CTM_NPMAX` | Integer | Maximum number of sensitivity parameters (default: 1) |
| `SEN_INPUT` | File path | Path to the DDM-3D control file |
| `DDM3D_HIGH` | Y/N | Enables second-order sensitivity calculations |
| `DDM3D_RST` | Y/N | Read sensitivity restart from SENGRID file |
| `DDM3D_BCS` | Y/N | Read boundary condition sensitivities |
| `S_ICpath` / `S_ICfile` | Path/Filename | Sensitivity initial condition file location |

**I/O API consideration**: DDM-3D applications with many parameters may exceed the default I/O API limit of 64 open files (MXFILE3) or 2048 variables per file (MXVARS3). Users should compile I/O API with "large file" support or reduce NPMAX accordingly.

Sources: [CMAQ_UG_ch10_HDDM-3D.md](DOCS/Users_Guide/CMAQ_UG_ch10_HDDM-3D.md#L32-L60), [DDM3D_DEFN.F](CCTM/src/ddm3d/DDM3D_DEFN.F#L183-L420)

## Known Limitations

- **STAGE incompatibility**: DDM-3D cannot be compiled with the STAGE deposition model. Use `m3dry` exclusively.
- **Second-order aerosol**: Higher-order aerosol thermodynamic sensitivities (aero_sens_calc2) are explicitly disabled in the current codebase via a `cycle` statement in `aero_sens_driver.F`.
- **DDM-3D with Rosenbrock**: The Rosenbrock solver is recommended for mechanisms like `cb6r5m_ae7_aq` where stiff chemistry demands implicit integration; DDM-3D supports all three gas solvers (EBI, Rosenbrock, SMVGear).
- **PVO3 requirement**: Potential vorticity sensitivity requires `CTM_PVO3 = Y` in the base model build.

Sources: [aero_sens_driver.F](CCTM/src/ddm3d/aero_sens_driver.F#L180-L190), [CMAQ-Release-Notes:-Instrumented-Models:-CMAQ-DDM3D.md](DOCS/Release_Notes/CMAQ-Release-Notes:-Instrumented-Models:-CMAQ-DDM3D.md#L1-L20)

## Next Steps

- Configure and run a sensitivity simulation: [Running Your First Simulation](6-benchmark-tutorial-walkthrough)
- Explore source apportionment with ISAM: [Integrated Source Apportionment Method (ISAM)](22-integrated-source-apportionment-method-isam)
- Understand chemical mechanism compilation: [Chemical Mechanism Compilation Workflow](12-chemical-mechanism-compilation-workflow)
- Review process analysis diagnostics: [Process Analysis (IPR, IRR, Budget Tool)](25-process-analysis-ipr-irr-budget-tool)