This page documents the parallel execution model, domain decomposition strategy, inter-processor communication patterns, and performance tuning parameters of the CMAQ Chemical Transport Model (CCTM). It targets developers who need to understand how CMAQ scales across distributed-memory clusters and how to optimize compilation and runtime configurations for specific hardware.

## Parallel Architecture Overview

CMAQ employs a **two-dimensional spatial domain decomposition** over an MPI communicator. The horizontal grid (NCOLS × NROWS) is partitioned into rectangular subdomains distributed across a processor mesh of NPCOL × NPROW ranks. Each MPI rank owns a contiguous tile of the global domain and performs all science computations — gas-phase chemistry, aerosol dynamics, advection, diffusion, deposition — independently on its local subdomain. The only inter-processor communication occurs at subdomain boundaries (halo exchange) and during collective I/O operations.

The parallel architecture is activated at compile time through the `-Dparallel` preprocessor flag, which substitutes the stencil-exchange (STENEX) communication library for the serial no-op equivalents. A secondary flag, `-Dparallel_io`, enables distributed I/O where multiple processors participate in file reads.

```mermaid
graph TB
    subgraph "MPI Rank 0"
        SD0[Subdomain Tile]
        H0[Halo Boundary]
    end
    subgraph "MPI Rank 1"
        SD1[Subdomain Tile]
        H1[Halo Boundary]
    end
    subgraph "MPI Rank 2"
        SD2[Subdomain Tile]
        H2[Halo Boundary]
    end
    subgraph "MPI Rank 3"
        SD3[Subdomain Tile]
        H3[Halo Boundary]
    end

    SD0 <-->|Halo Exchange| SD1
    SD1 <-->|Halo Exchange| SD3
    SD0 <-->|Halo Exchange| SD2
    SD2 <-->|Halo Exchange| SD3

    IOPE[IO_PE: Rank 0] -.->|MPI_SEND/RECV| GATHER[Gather subdomain data]
    GATHER -.->|WRITE3| NCDF[(NetCDF Output)]

    style SD0 fill:#cde8f5
    style SD1 fill:#cde8f5
    style SD2 fill:#cde8f5
    style SD3 fill:#cde8f5
    style H0 fill:#f5c6d0
    style H1 fill:#f5c6d0
    style H2 fill:#f5c6d0
    style H3 fill:#f5c6d0
```

Sources: [cmaq_main.F](CCTM/src/driver/cmaq_main.F#L55-L67), [mpcomm_init.F](CCTM/src/par/mpi/mpcomm_init.F#L60-L95), [driver.F](CCTM/src/driver/driver.F#L429-L451)

## Domain Decomposition and Subdomain Mapping

The grid decomposition is computed at initialization by `SUBDMAP`, which divides the global NCOLS × NROWS domain into NPCOL × NPROW tiles. The algorithm uses integer division to determine the base tile size, then distributes any remainder columns and rows evenly across the leading processor columns and rows. This ensures load balance when the global dimensions are not perfectly divisible by the processor mesh.

The decomposition produces four mapping arrays: `NCOLS_PE` and `NROWS_PE` store the local dimensions for each rank, while `COLSX_PE` and `ROWSX_PE` store the global column and row index ranges. These mappings are stored in Fortran COMMON blocks (`PIOGRID.EXT`, `PIOMAPS.EXT`) so that all parallel I/O routines can access them without passing arguments through the call stack — a deliberate design choice to **hide parallelism from the science code**.

| Parameter | Description | Source |
|---|---|---|
| `NPCOL` | Number of processors along the column (x) dimension | [driver.F](CCTM/src/driver/driver.F#L402) |
| `NPROW` | Number of processors along the row (y) dimension | [driver.F](CCTM/src/driver/driver.F#L403) |
| `NCOLS_PE(i)` | Column count for processor i | [subdmap.f](CCTM/src/PARIO/subdmap.f#L60) |
| `COLSX_PE(2,i)` | Global column range [start, end] for processor i | [subdmap.f](CCTM/src/PARIO/subdmap.f#L61) |
| `MAXCELLS` | Maximum subdomain size across all PEs | [subdmap.f](CCTM/src/PARIO/subdmap.f#L62) |

The remainder distribution algorithm spreads extra columns to the first `(NCOLS - NPCOL*NCOLX)` processor columns and extra rows to the first `(NROWS - NPROW*NROWX)` processor rows:

```fortran
DO I = 1, NCOLS - NPCOL*NCOLX       ! Spread out remaining columns
   NCOLS_WE( I ) = NCOLS_WE( I ) + 1
END DO
DO I = 1, NROWS - NPROW*NROWX
   NROWS_SN( I ) = NROWS_SN( I ) + 1     ! Spread out remaining rows
END DO
```

Sources: [subdmap.f](CCTM/src/PARIO/subdmap.f#L128-L175), [pio_init.f](CCTM/src/PARIO/pio_init.f#L78-L100)

## MPI Initialization and Runtime Environment Distribution

The parallel execution path begins in `CMAQ_MAIN` ([cmaq_main.F](CCTM/src/driver/cmaq_main.F#L55-L67)), which calls `MPCOMM_INIT` to bootstrap the MPI runtime. This routine invokes `MPI_INIT`, `MPI_COMM_SIZE`, and `MPI_COMM_RANK` to establish the communicator and identify each rank. The wall-clock timer is captured via `MPI_WTIME` at this point for elapsed-time reporting.

When compiled with the `-Dcluster` flag, `MPCOMM_INIT` calls `distr_env` ([distr_env.c](CCTM/src/par/mpi/distr_env.c#L35-L130)), a C routine that serializes the entire environment variable table on rank 0 and broadcasts it to all other ranks via `MPI_Bcast`. Each receiving rank then reconstructs its environment using `setenv()`. This mechanism ensures that all compute nodes receive identical runtime configuration (e.g., `CCTM_INPUT_DIR`, `GRID_NAME`, mechanism selections) without requiring a shared filesystem for environment setup.

```mermaid
sequenceDiagram
    participant Script as Run Script
    participant R0 as MPI Rank 0
    participant MPI as MPI Runtime
    participant RN as MPI Rank N

    Script->>R0: mpiexec -n N cmaq.exe
    R0->>MPI: MPI_INIT()
    MPI-->>R0: MPI_COMM_WORLD
    R0->>MPI: MPI_COMM_SIZE() → NPROCS
    R0->>MPI: MPI_COMM_RANK() → MYPE
    R0->>R0: Serialize environ[]
    R0->>MPI: MPI_Bcast(total_size)
    MPI-->>RN: Broadcast total_size
    R0->>MPI: MPI_Bcast(env_buffer)
    MPI-->>RN: Broadcast env_buffer
    RN->>RN: Reconstruct via setenv()
    MPI->>R0: MPI_Barrier()
```

Sources: [cmaq_main.F](CCTM/src/driver/cmaq_main.F#L55-L72), [mpcomm_init.F](CCTM/src/par/mpi/mpcomm_init.F#L60-L110), [distr_env.c](CCTM/src/par/mpi/distr_env.c#L35-L137)

## Stencil Exchange Library (STENEX)

The **STENEX** (Stencil Exchange) module is the core inter-processor communication layer, providing two parallel implementations: a full MPI-based version (`se/`) and a serial no-op version (`noop/`). The active implementation is selected at compile time via the `USE SE_MODULES` / `USE NOOP_MODULES` conditional in [driver.F](CCTM/src/driver/driver.F#L158-L162).

STENEX provides a generic interface `se_comm` with overloaded procedures for 1D through 5D arrays, enabling halo exchange for any field dimensionality used in the model. The communication pattern follows an **8-neighbor stencil** (N, NE, E, SE, S, SW, W, NW), encoded as a 16-character direction string where each 2-digit field indicates whether communication is needed in that direction:

```fortran
! Direction string format: NN EE SS WW NENE SESE SWSW NWNW
! Example: "01 01 01 01 00 00 00 00" — communicate N, E, S, W only
```

The neighbor processor mapping is stored in `se_ngb_pe(8)`, populated during `se_init` from the Cartesian decomposition. For each science process, the required communication directions are determined by the stencil footprint: advection needs 2 neighbors (upwind), horizontal diffusion needs 4, and cloud/aerosol processes may need 8 for diagonal coupling.

| STENEX Module | Purpose | File |
|---|---|---|
| `se_comm_module` | Directional halo exchange (se_pe_comm1..5) | [se_comm_module.f](CCTM/src/STENEX/se/se_comm_module.f#L30-L60) |
| `se_global_sum_module` | MPI_ALLREDUCE summation across ranks | se_global_sum_module.f |
| `se_global_max_module` | MPI_ALLREDUCE maximum across ranks | se_global_max_module.f |
| `se_gather_module` | Gather distributed arrays to rank 0 | se_gather_module.f |
| `se_bndy_copy_module` | Boundary condition propagation | se_bndy_copy_module.f |
| `noop_comm_module` | Serial pass-through (no communication) | noop_comm_module.f |

Sources: [se_comm_module.f](CCTM/src/STENEX/se/se_comm_module.f#L30-L100), [se_init_module.F](CCTM/src/STENEX/se/se_init_module.F#L55-L140), [driver.F](CCTM/src/driver/driver.F#L158-L162)

## Parallel I/O Architecture

CMAQ implements two I/O strategies controlled by compile-time preprocessor directives:

**Centralized I/O (default):** Only the designated I/O processor (`IO_PE`, typically rank 0) performs file reads and writes. All other ranks send their subdomain data via `MPI_SEND` to the I/O processor, which assembles the global array in a `WRITBUF` and calls the I/O API `WRITE3` once. The `PWRGRDD` routine ([pwrgrdd.f](CCTM/src/PARIO/pwrgrdd.f#L85-L120)) handles the gather-and-write cycle, using tagged messages (`TAG1 = 901` for processor ID, `TAG2 = 902` for data) to orchestrate the transfer.

**Distributed I/O (`-Dparallel_io`):** When this flag is enabled, every rank whose column index is a multiple of `NPCOL` (i.e., the leftmost rank in each processor row) acts as an I/O processor for its row. This reduces the communication bottleneck by partitioning I/O across `NPROW` writers instead of concentrating it on a single rank.

```mermaid
graph LR
    subgraph "Centralized I/O"
        R1[Rank 1] -->|MPI_SEND| R0[Rank 0 / IO_PE]
        R2[Rank 2] -->|MPI_SEND| R0
        R3[Rank 3] -->|MPI_SEND| R0
        R0 -->|WRITE3| NCDF[(NetCDF)]
    end

    subgraph "Distributed I/O (-Dparallel_io)"
        R1a[Rank 0/IO] -->|WRITE3| NCDF1
        R2a[Rank 1] -->|MPI_SEND| R1a
        R3a[Rank 2/IO] -->|WRITE3| NCDF2
        R4a[Rank 3] -->|MPI_SEND| R3a
    end
```

The I/O processor selection logic in [driver.F](CCTM/src/driver/driver.F#L429-L436) uses `IO_PE_INCLUSIVE` to determine which ranks participate in file reads:

```fortran
#ifdef parallel_io
         IF ( MOD( MYPE, NPCOL ) .EQ. 0 ) THEN
            IO_PE_INCLUSIVE = .TRUE.
```

Sources: [pwrite3.f](CCTM/src/PARIO/pwrite3.f#L80-L140), [pwrgrdd.f](CCTM/src/PARIO/pwrgrdd.f#L85-L200), [pio_init.f](CCTM/src/PARIO/pio_init.f#L90-L120), [driver.F](CCTM/src/driver/driver.F#L429-L440)

## Chemistry Solver Parallelism

Gas-phase chemistry in CMAQ uses the **Euler Backward Iterative (EBI)** solver, which operates independently on each grid cell within a subdomain. Since there is no inter-cell dependency within the chemistry step, the solver naturally exploits the **embarrassingly parallel** structure of the local subdomain loop. The `CHEM` driver ([hrdriver.F](CCTM/src/gas/ebi_cb6r3_ae7_aq/hrdriver.F#L90-L120)) loops over all cells `(C, R, L)` owned by the local rank, calling the EBI solver for each independently.

This cell-level independence means chemistry scales linearly with subdomain size — the primary parallelism constraint is the halo exchange that must complete before chemistry begins (to ensure boundary concentrations from neighboring subdomains are available).

Alternative solvers (ROS3, SMVGEAR) follow the same per-cell execution pattern, differing only in the numerical method used within each cell's solve loop.

Sources: [hrdriver.F](CCTM/src/gas/ebi_cb6r3_ae7_aq/hrdriver.F#L90-L120)

## Compiler Configuration and Optimization Flags

The build configuration script ([config_cmaq.csh](config_cmaq.csh#L1-L250)) defines three compiler profiles — Intel, PGI, and GCC — each with aggressive optimization flags tuned for scientific computing workloads.

| Compiler | myFC | myFSTD (optimization flags) | Notes |
|---|---|---|---|
| Intel | `mpiifort` | `-O3 -fno-alias -mp1 -fp-model source -ftz -simd -align all -xHost -vec-guard-write -unroll-aggressive` | SIMD auto-vectorization, host-specific codegen |
| PGI | `mpifort` | `-O3` + `-mcmodel=medium -tp px` | Medium memory model for large arrays |
| GCC | `mpifort` | `-O3 -funroll-loops -finit-character=32 -ftree-vectorize -ftree-loop-if-convert -finline-limit=512` | Loop unrolling and tree vectorization |

Key optimization characteristics:

- **`-fno-alias`** (Intel): Informs the compiler that pointers do not alias, enabling more aggressive register allocation and vectorization.
- **`-simd`** (Intel): Enables SIMD instruction generation for eligible loops — critical for chemistry solver inner loops over species.
- **`-ftree-vectorize`** (GCC): Enables auto-vectorization at O3, targeting the per-cell chemistry loops.
- **`-funroll-loops`** (GCC/Intel): Unrolls loops to reduce branch overhead in tight inner loops.
- **`-fp-model source`** (Intel): Preserves source-level floating-point semantics, essential for reproducibility in scientific computation.

OpenMP is explicitly **not supported** in CMAQ (`myLINK_FLAG` leaves `-qopenmp-simd` / `-fopenmp` commented out). The parallelism model relies exclusively on MPI.

Sources: [config_cmaq.csh](config_cmaq.csh#L65-L145)

## Performance Tuning Guidelines

### Processor Mesh Configuration

The choice of NPCOL × NPROW affects both load balance and communication volume:

| Grid Shape | Communication Cost | Recommendation |
|---|---|---|
| Square mesh (NPCOL ≈ NPROW) | Minimal perimeter-to-area ratio | **Optimal** for most configurations |
| Wide mesh (NPCOL >> NPROW) | Increased north/south halo exchange | Use when row dimension >> column dimension |
| Tall mesh (NPROW >> NPCOL) | Increased east/west halo exchange | Use when column dimension >> row dimension |
| 1D decomposition | Maximum communication per PE | Avoid except for debugging |

For a 100 × 100 grid with 16 processors, `NPCOL=4, NPROW=4` yields 25×25 tiles with minimal boundary exchange. `NPCOL=16, NPROW=1` produces 6×100 tiles with excessive inter-processor communication along the 100-cell boundary.

### I/O Strategy Selection

Use centralized I/O for simulations with moderate grid sizes (NCOLS × NROWS < 10^6 cells). Switch to distributed I/O (`-Dparallel_io`) for larger grids where the single-rank gather becomes a bottleneck. The trade-off is that distributed I/O requires all `NPROW` I/O ranks to have file system access simultaneously, which may stress parallel file systems.

### Memory Considerations

The parallel I/O buffer `WRITBUF` is allocated on the I/O processor to hold the full global array ([pwrgrdd.f](CCTM/src/PARIO/pwrgrdd.f#L110-L125)). For large grids with many species, this can exceed available memory on rank 0. The 2012 optimization ([pwrgrdd.f](CCTM/src/PARIO/pwrgrdd.f#L45)) limits `WRITBUF` and `RECVBUF` allocation to the I/O PE only, reducing aggregate memory across the cluster.

### Halo Exchange Minimization

Each science module declares its stencil footprint through direction strings passed to `se_comm`. Modules with compact stencils (e.g., vertical diffusion, which only communicates vertically within a rank) incur zero MPI traffic. Horizontal advection and diffusion are the primary halo exchange contributors. When adding new science modules, minimize the stencil width to reduce the 8-neighbor communication pattern to only the required directions.

Sources: [driver.F](CCTM/src/driver/driver.F#L450-L458), [subdmap.f](CCTM/src/PARIO/subdmap.f#L155-L175), [pwrgrdd.f](CCTM/src/PARIO/pwrgrdd.f#L42-L50)

## Serial Fallback (par_noop)

CMAQ maintains a serial execution path through the `par_noop` module ([par_init_noop.F](CCTM/src/par/par_noop/par_init_noop.F#L30-L115)). When compiled without `-Dparallel`, `PAR_INIT` sets `NPROCS=1`, `MYPE=0`, and calls the same `GRID_INIT` routine used in parallel mode. The no-op stencil exchange modules pass data through without communication, and the no-op I/O routines call the serial I/O API directly. This design ensures that the science code remains identical between serial and parallel builds, minimizing maintenance burden and eliminating divergence bugs.

Sources: [par_init_noop.F](CCTM/src/par/par_noop/par_init_noop.F#L30-L115), [noop_comm_module.f](CCTM/src/STENEX/noop/noop_comm_module.f)

## Runtime Diagnostics

The main driver logs the processor topology at initialization ([driver.F](CCTM/src/driver/driver.F#L401-L409)):

```
 MYPE -> NPROCS:     0   16
 MYPE -> NPCOL:      0    4
 MYPE -> NPROW:      0    4
 MYPE -> MY_NCOLS:   0   25
 MYPE -> MY_NROWS:   0   25
 MYPE -> GL_NCOLS:   0  100
 MYPE -> GL_NROWS:   0  100
```

Wall-clock timing is captured at MPI initialization and finalization in `CMAQ_MAIN`, reporting elapsed time for the complete simulation. Per-module timing can be enabled through the process analysis (IPR/IRR) diagnostic system described in [Process Analysis (IPR, IRR, Budget Tool)](25-process-analysis-ipr-irr-budget-tool).