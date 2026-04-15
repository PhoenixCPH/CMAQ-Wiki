Atmospheric transport in CMAQ resolves the movement of chemical species through the modeled domain via four distinct physical operators: horizontal advection, vertical advection, horizontal diffusion, and vertical diffusion. These processes are computed using operator splitting within the `SCIPROC` synchronization loop, each governed by its own numerical scheme and stability constraint. Understanding the transport architecture is essential for diagnosing numerical dispersion, tuning time-step parameters, and extending CMAQ to new coordinate systems or advection schemes.

## Transport Architecture and Operator Splitting

The CMAQ transport system decomposes the three-dimensional continuity equation into directional operators applied sequentially within each synchronization time step. This Strang-splitting approach treats transport and chemistry as separate physical processes, enabling each to use its optimal numerical method and time scale.

The operator sequence within `SCIPROC` follows a symmetric pattern centered on chemistry:

```mermaid
flowchart TD
    A["Start Sync Step\nTSTEP(2)"] --> B["VDIFF\nVertical Diffusion +\nDry Deposition +\nEmissions"]
    B --> C["COUPLE\nUnit conversion for\nadvection"]
    C --> D["HADV\nHorizontal Advection\nPPM scheme"]
    D --> E["ZADV\nVertical Advection\nPPM scheme"]
    E --> F["HDIFF\nHorizontal Diffusion\nMultiscale K-theory"]
    F --> G["DECOUPLE\nRestore units"]
    G --> H["PHOT\nPhotolysis"]
    H --> I["CLDPROC\nCloud Chemistry"]
    I --> J["CHEM\nGas/Aerosol Chemistry"]
    J --> K["AERO\nAerosol Dynamics"]
    K --> L["Next Sync Step"]

    style B fill:#e1f5fe
    style D fill:#fff3e0
    style E fill:#fff3e0
    style F fill:#f3e5f5
```

The transport sub-operators — VDIFF, HADV, ZADV, and HDIFF — are orchestrated by the `SCIPROC` driver, which advances the concentration field `CGRID` through each process before and after the chemistry step [sciproc.F](CCTM/src/driver/sciproc.F#L231-L277). The `COUPLE` and `DECOUPLE` wrappers handle unit conversions between transport units (mass-weighted by the metric tensor determinant) and the standard concentration units used by chemistry [sciproc.F](CCTM/src/driver/sciproc.F#L246-L253).

## Horizontal Advection (HADV)

Horizontal advection transports species across the model grid using the Piecewise Parabolic Method (PPM), a high-order conservative scheme that minimizes numerical diffusion while maintaining monotonicity and positive definiteness. The algorithm, originally developed by Colella and Woodward (1984), reconstructs a piecewise continuous parabola within each cell from cell-averaged concentrations, then computes fluxes at cell interfaces based on the local velocity field.

### PPM Algorithm Structure

The horizontal advection module resides in `CCTM/src/hadv/ppm/` and applies the one-dimensional PPM operator sequentially along the x1 and x2 coordinate directions. The core computational routine `HPPM` implements the parabolic reconstruction:

1. **Parabolic reconstruction**: For each cell, a parabola is fitted using the cell-average and edge values derived from a cumulative mass function.
2. **Monotonicity enforcement**: Edge slopes are limited to prevent overshoots and undershoots, ensuring the solution remains bounded by neighboring cell averages.
3. **Flux computation**: The reconstructed profile is integrated over the distance traveled by the flow during the time step, producing upwind and downwind fluxes at each cell interface.
4. **Conservative update**: Cell concentrations are updated from the net flux divergence.

The scheme is positive definite and monotonic by construction, causing small numerical diffusion while sharply resolving concentration gradients [hppm.F](CCTM/src/hadv/ppm/hppm.F#L26-L39). The horizontal advection driver `HADV` orchestrates x-direction and y-direction sweeps via `X_PPM` and `Y_PPM`, managing boundary conditions through `RDBCON` and `ADVBC_MAP` [hadvppm.F](CCTM/src/hadv/ppm/hadvppm.F#L21-L28).

### Courant–Friedrichs–Lewy (CFL) Condition

Advection time steps are determined by the CFL stability criterion, which limits the distance a parcel can travel per time step to less than one grid cell. The `ADVSTEP` routine computes layer-dependent advection sub-steps `ASTEP` by evaluating the maximum Courant number across the domain:

```mermaid
flowchart LR
    A["Wind Field\nUWIND, VWIND"] --> B["HVELOC\nContravariant\nVelocities + HDIV"]
    B --> C["CFL Evaluation\nper grid cell"]
    C --> D["Global Max\nCourant Number"]
    D --> E{"CFL > 1?"}
    E -->|Yes| F["Sub-cycle\nASTEP < TSTEP"]
    E -->|No| G["ASTEP = TSTEP"]
    F --> H["Layer-dependent\nadvection steps"]
    G --> H
```

The CFL constraint is applied independently in each contravariant direction, with the minimum time step governing the global synchronization. The default CFL limit is 0.9, configurable via environment variable [advstep.F](CCTM/src/driver/advstep.F#L24-L31). Additionally, horizontal divergence is incorporated into the stability assessment to prevent mass conservation errors in strongly convergent flow regions [advstep.F](CCTM/src/driver/advstep.F#L84-L85).

## Vertical Advection (ZADV)

Vertical advection resolves transport along the x3 (vertical) coordinate using the same PPM scheme as horizontal advection, but with critical differences in boundary condition treatment and velocity field derivation. The vertical velocity is diagnosed from mass continuity rather than read directly from meteorological input, ensuring consistency with the horizontal flow field.

### Implementation Variants

Two vertical advection implementations exist, selected at compile time:

| Variant | Directory | Use Case |
|---------|-----------|----------|
| `local_cons` | `CCTM/src/vadv/local_cons/` | Standard CMAQ with local mass conservation |
| `wrf_cons` | `CCTM/src/vadv/wrf_cons/` | WRF-CMAQ coupled mode with WRF-consistent vertical coordinate |

Both variants share the same `VPPM` core routine, which applies the piecewise parabolic method to the vertical dimension [vppm.F](CCTM/src/vadv/local_cons/vppm.F#L37-L51). The driver `ZADV` manages the vertical velocity computation, CFL sub-cycling, and boundary condition application at the surface and model top [zadvyppm.F](CCTM/src/vadv/local_cons/zadvyppm.F#L21-L31).

### Vertical Velocity Diagnosis

The vertical velocity field `W_VEL` is derived from the horizontal divergence via the continuity equation, ensuring that mass is conserved across the three-dimensional domain. This diagnostic approach eliminates inconsistencies that would arise from independently specified horizontal and vertical wind fields. The velocity adjustment in `VPPM` uses a square-root correction to handle conditions where the Courant number approaches unity, reflecting the second-order polynomial relationship between flux and velocity [vppm.F](CCTM/src/vadv/local_cons/vppm.F#L103-L108).

## Horizontal Diffusion (HDIFF)

Horizontal diffusion models sub-grid-scale turbulent mixing using K-theory, where the diffusive flux is proportional to the concentration gradient. The multiscale diffusion implementation computes contravariant diffusivities that account for grid deformation in curvilinear coordinates.

### Multiscale Diffusion Formulation

The horizontal diffusion module `CCTM/src/hdiff/multiscale/` implements a generalized three-dimensional diffusion operator that accommodates spatially varying diffusivity fields. The core algorithm proceeds as follows:

1. **Deformation computation**: The `DEFORM` routine calculates the grid deformation tensor, transforming physical-space diffusivities into computational-space contravariant components [deform.F](CCTM/src/hdiff/multiscale/deform.F#L1-L50).
2. **Contravariant diffusivity**: `HCDIFF3D` computes the x1 and x2 contravariant diffusivities (K11BAR, K22BAR) from the physical horizontal diffusivity constant, accounting for the map scale factor and layer thickness [hcdiff3d.F](CCTM/src/hdiff/multiscale/hcdiff3d.F#L24-L27).
3. **Density-weighted Jacobian**: The `RHO_J` factor (air density times the metric tensor determinant) is applied to maintain conservation in the transport coordinate system [rho_j.F](CCTM/src/hdiff/multiscale/rho_j.F#L1-L50).
4. **Explicit diffusion step**: The concentration field is updated using an explicit finite-difference approximation of the diffusion operator, with Dirichlet (zero-flux) boundary conditions at the domain perimeter [hdiff.F](CCTM/src/hdiff/multiscale/hdiff.F#L25-L27).

The diffusion time step is constrained by the von Neumann stability criterion for explicit diffusion, which scales with the square of the grid spacing. This typically permits larger time steps than advection, as diffusion is a parabolic rather than hyperbolic process.

## Vertical Diffusion (VDIFF)

Vertical diffusion represents turbulent mixing in the planetary boundary layer (PBL) and free atmosphere, coupling with dry deposition at the surface and entrainment at the PBL top. CMAQ implements the Asymmetric Convective Model version 2 (ACM2), which combines non-local upward transport in convective conditions with local eddy diffusion for downward transport and stable conditions.

### ACM2 Algorithm

The ACM2 scheme, developed by Pleim (2006, 2014), partitions vertical mixing into two components:

**Non-local convective transport**: In unstable conditions, large eddies carry parcels upward from the surface layer to multiple levels above the PBL top in a single step. This is implemented as an explicit mixing matrix that redistributes mass from the surface layer to all levels within the convective PBL [vdiffacmx.F](CCTM/src/vdiff/acm2_m3dry/vdiffacmx.F#L23-L26).

**Local eddy diffusion**: Downward transport and mixing in stable conditions follow K-theory, solved implicitly using the Crank–Nicolson method (θ = 0.5) for numerical stability. The resulting tridiagonal system is solved column-by-column using the Thomas algorithm [tri.F](CCTM/src/vdiff/acm2_m3dry/tri.F#L28-L46).

### Eddy Diffusivity Computation

The eddy diffusivity coefficient Kz is computed by `EDDYX` using two alternative formulations depending on atmospheric stability:

| Regime | Method | Reference |
|--------|--------|-----------|
| Unstable (convective) | Boundary layer scaling: Kz = k·u*·z·(1−z/h)²/φh | Högström and Boville (1993) |
| Stable | Local Richardson number scaling with vertical shear | Liu and Carroll (1996) |

The asymptotic mixing length is set to 80 m, and the critical Richardson number is 0.25 [eddyx.F](CCTM/src/vdiff/acm2_m3dry/eddyx.F#L59-L60). The bulk Richardson number determines the stability regime, with the appropriate formulation applied at each grid cell and vertical level.

### Dry Deposition Coupling

VDIFF integrates dry deposition as a lower boundary condition, computing species-specific deposition velocities and fluxes at the surface. The deposition module shares data structures with the vertical diffusion solver through the `ASX_DATA_MOD` common module, enabling consistent treatment of surface exchange across the M3DRY and STAGE dry deposition schemes [vdiffacmx.F](CCTM/src/vdiff/acm2_m3dry/vdiffacmx.F#L55-L56).

### Implementation Variants

Two vertical diffusion implementations exist, corresponding to the dry deposition scheme in use:

| Variant | Directory | Dry Deposition Scheme |
|---------|-----------|----------------------|
| `acm2_m3dry` | `CCTM/src/vdiff/acm2_m3dry/` | M3DRY (legacy) |
| `acm2_stage` | `CCTM/src/vdiff/acm2_stage/` | STAGE (surface-tiled) |

Both share identical ACM2 transport algorithms but differ in their dry deposition coupling and surface exchange parameterizations.

## Transport Units and Coordinate System

CMAQ transport operates in a generalized coordinate system where concentrations are stored in transport units: **CGRID = √(det(metric tensor)) × concentration**. This formulation ensures mass conservation under coordinate transformations and simplifies the flux-divergence form of the continuity equation.

The metric tensor determinant accounts for grid cell area variations in curvilinear projections (Lambert conformal, polar stereographic). The `COUPLE` routine converts from chemistry units to transport units before advection and diffusion, while `DECOUPLE` reverses the transformation afterward [sciproc.F](CCTM/src/driver/sciproc.F#L250-L277). The boundary condition routine `RDBCON` scales boundary concentrations by the square root of the metric tensor determinant for consistency [hadvppm.F](CCTM/src/hadv/ppm/hadvppm.F#L27-L29).

## Parallel Implementation and Ghost Cells

All transport modules support MPI-based domain decomposition through the Stencil Exchange Library (STENEX). Ghost cells surrounding each processor's subdomain are updated before transport operations to ensure that finite-difference stencils have access to neighboring data.

The communication pattern for horizontal advection follows a two-phase approach: MPI communication occurs in the caller (`HADV`) before invoking the one-dimensional PPM solver, which operates only on local data [hppm.F](CCTM/src/hadv/ppm/hppm.F#L120-L122). This design minimizes communication overhead by batching halo exchanges across all species and layers simultaneously.

## Configuration and Tuning Parameters

Transport behavior is controlled through environment variables and namelist parameters:

| Parameter | Description | Default | Source |
|-----------|-------------|---------|--------|
| `CFL` | Maximum Courant number for advection | 0.9 | [advstep.F](CCTM/src/driver/advstep.F#L92-L93) |
| `HDIV_LIM` | Horizontal divergence limit for timestep | 0.9 | [advstep.F](CCTM/src/driver/advstep.F#L92-L93) |
| `VDIFF_DIAG_FILE` | Output vertical diffusion diagnostics | OFF | Release notes |
| `KZMIN` | Minimum eddy diffusivity (m²/s) | Configuration-dependent | [eddyx.F](CCTM/src/vdiff/acm2_m3dry/eddyx.F#L67) |
| `RLAM` | Asymptotic mixing length (m) | 80.0 | [eddyx.F](CCTM/src/vdiff/acm2_m3dry/eddyx.F#L59) |
| `RIC` | Critical Richardson number | 0.25 | [eddyx.F](CCTM/src/vdiff/acm2_m3dry/eddyx.F#L60) |

## Process Analysis Integration

Transport processes are tracked by the Inline Process Analysis (IPR) system, which accumulates concentration changes attributable to each operator. The IPR tags `IPR_VDIF`, `IPR_ZADV`, `IPR_HDIF`, and the `BUDGET_HPPM` diagnostic enable post-simulation attribution of concentration changes to specific transport mechanisms [sciproc.F](CCTM/src/driver/sciproc.F#L71-L73).

## Instrumented Model Support

Both DDM-3D (sensitivity analysis) and ISAM (source apportionment) extend the transport operators to track sensitivity coefficients and source tags alongside the base concentration field. The transport routines accept optional arguments `SEN` (DDM-3D) and `SA_CON` (ISAM) that are advected and diffused using identical numerical schemes, ensuring consistent treatment of sensitivity and source information [vppm.F](CCTM/src/vadv/local_cons/vppm.F#L28-L34). The ISAM implementation preserves tag mass through transport by applying the same operator splitting sequence to the tag concentration field [hdiff.F](CCTM/src/hdiff/multiscale/hdiff.F#L87-L89).

## Related Pages

- [Gas-Phase Chemistry Solvers](13-gas-phase-chemistry-solvers) — Chemistry operators that follow transport in the splitting sequence
- [Dry Deposition and Air-Surface Exchange](17-dry-deposition-and-air-surface-exchange) — Surface boundary conditions coupled to VDIFF
- [WRF-CMAQ Two-Way Coupling](26-wrf-cmaq-two-way-coupling) — How transport coordinates and velocities are exchanged with WRF
- [Process Analysis (IPR, IRR, Budget Tool)](25-process-analysis-ipr-irr-budget-tool) — Diagnosing transport contributions to concentration changes