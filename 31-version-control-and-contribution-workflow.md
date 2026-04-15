This page documents the version control architecture and contribution workflow for the CMAQ modeling system. CMAQ operates as an open-source project on GitHub under the USEPA organization, using a **Forking Workflow** that enables community members to propose changes while maintaining centralized quality control. The workflow encompasses repository structure, branch management, contribution guidelines, and the code review pipeline used by the EPA development team.

Sources: [README.md](README.md#L1-L104), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L1-L161)

## Repository Architecture and Branch Strategy

The CMAQ repository follows a multi-branch architecture designed to support simultaneous stable releases, ongoing development, and targeted bugfix distribution. Each official release lives on its own version branch, while the `main` branch always points to the most recently released stable version.

```mermaid
graph TB
    subgraph "Release Branches"
        main["main (Latest Release v5.5)"]
        v55plus["5.5+ (Bugfix Branch)"]
        v54["5.4"]
        v533["5.3.3"]
    end
    
    subgraph "Development Feature Branches"
        feature1["Feature Branches"]
        beta["Beta Development (v14.3.b0-b4)"]
    end
    
    subgraph "Community Forks"
        fork1["Contributor Fork A"]
        fork2["Contributor Fork B"]
    end
    
    fork1 -- Pull Request --> main
    fork2 -- Pull Request --> v55plus
    v55plus -. Tagged Releases .-> v55tag["CMAQv5.5.0.3_11Jul2025"]
    
    beta -- Testing Cycle --> main
    
    style main fill:#4CAF50,color:#fff
    style v55plus fill:#FF9800,color:#fff
    style fork1 fill:#2196F3,color:#fff
    style fork2 fill:#2196F3,color:#fff
```

Sources: [README.md](README.md#L52-L72), [CMAQ_Bugfix_Branch.md](DOCS/CMAQ-Bugfix-Branch.md#L1-L15)

The repository maintains historical branches dating back to version 4.7.1, alongside specialized branches for experimental features such as `MPAS_CMAQ` and `CMAQ-PFAS`. The transition from CVS to Git occurred in version 5.0.2, modernizing the project's version control infrastructure.

| Branch Pattern | Purpose | Example |
|----------------|---------|---------|
| `main` | Latest stable release | v5.5 |
| `5.X+` | Active bugfix branch for version X | `5.5+`, `5.4+` |
| `5.X.Y` | Specific version snapshot | `5.3.3` |
| `5.X_FeatureName` | Feature-specific development | `5.4_SAPRC22` |
| `FeatureName` | Experimental/coupled models | `MPAS_CMAQ`, `CMAQ-PFAS` |

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L35-L52)

## Development Lifecycle

CMAQ follows a structured release lifecycle with distinct phases for development, testing, and public release. The versioning scheme uses a three-part system: major version, minor version, and patch/build number.

```mermaid
flowchart LR
    A["v14.3.b0\nInternal EPA Build"] --> B["v14.3.b1\nPublic Beta Release"]
    B --> C["v14.3.b2-b4\nIterative Testing\n& Bug Fixes"]
    C --> D["v14.3\nStable Public Release"]
    D --> E["v14.3.0.1\nTagged Bugfix"]
    E --> F["v14.3.0.2\nTagged Bugfix"]
    
    style A fill:#9E9E9E,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#2196F3,color:#fff
    style F fill:#2196F3,color:#fff
```

**Beta Phase**: Approximately six months before each stable release, EPA publishes an unofficial development version to the public. During this period, community members can submit contributions, test the code, and provide feedback. The beta version follows an incremental tagging pattern (`.b0`, `.b1`, `.b2`, etc.) as issues are resolved.

**Major vs. Minor Version Increments**: Minor version updates (second number) introduce significant new features that may affect model results while maintaining input compatibility within the same major version. Major version increments (first number) indicate structural changes that may require modifications to existing inputs or configurations.

Sources: [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L55-L89)

## Contribution Workflow: Step-by-Step

Contributing to CMAQ follows a standardized forking workflow. The process begins with forking the repository and concludes with a pull request that undergoes EPA team review.

### 1. Fork and Clone

Create a personal fork of the repository at `https://github.com/USEPA/CMAQ`, then clone the appropriate branch:

```bash
git clone -b main https://github.com/<your_github_name>/CMAQ.git CMAQ_REPO
cd CMAQ_REPO
git status
```

### 2. Create a Feature Branch

Always work on a dedicated branch rather than modifying `main` directly:

```bash
git checkout -b 5.5_update
```

### 3. Make Changes and Commit

Edit files using your preferred editor, review changes with `git diff`, then stage and commit:

```bash
git add <modified_file>
git commit -m "Descriptive commit message referencing issue or feature"
```

### 4. Push and Create Pull Request

Push your branch to your fork and submit a pull request through the GitHub interface:

```bash
git push origin 5.5_update
```

If the push is rejected due to remote changes, synchronize first:

```bash
git pull
git push origin 5.5_update
```

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L48-L95), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L112-L126)

## Pull Request Requirements

Every contribution must include comprehensive documentation through the pull request template. The template enforces a structured submission format that ensures reviewers have sufficient context to evaluate the changes.

| Field | Description | Example |
|-------|-------------|---------|
| **Contact** | Developer name and affiliation | "J. Smith, UNC Chapel Hill" |
| **Type of code change** | Classification of the change | Bug fix, Enhancement, New feature, Documentation |
| **Description of changes** | Clear explanation of problem and solution | "Fixed array bounds error in VDIFF module..." |
| **Issue** | Link to relevant GitHub issue | "Resolves #199" |
| **Summary of Impact** | Effect on model predictions and runtime | "Changes O3 concentrations by <0.1%; negligible runtime impact" |
| **Tests conducted** | Domain, time period, and results | "BLDCHECK; June 1-2 2016 SEBENCH; Jan 2017 12US1" |

Sources: [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md#L1-L19)

## Issue Reporting Process

The project provides a structured issue template for reporting bugs or requesting features. Before filing an issue, users are directed to the [CMAS User Forum](https://forum.cmascenter.org/) for general support questions. Issues should be reserved for confirmed errors in CMAQ source code or documentation.

| Field | Purpose |
|-------|---------|
| **Description** | Clear and concise description of the issue |
| **Scope and Impact** | How other users might be affected |
| **Solution** | Known solution and timeline for sharing |
| **Additional context** | Supplementary information, logs, or screenshots |

Sources: [new-issue-.md](.github/ISSUE_TEMPLATE/new-issue-.md#L1-L25)

## Code Review Process

All submissions undergo thorough review by the EPA development team before incorporation into any release branch. The review evaluates multiple dimensions:

### Code Consistency Requirements

The CMAQ codebase enforces several architectural principles derived from object-oriented design concepts:

- **No global memory references across modules**: Eliminate common blocks across modules, hidden data paths, and "back doors"
- **Module encapsulation**: Each module must be controlled by a top-level class-driver routine with standardized arguments (`CGRID`, `Date`, `Time`, `TimeStep`)
- **Self-documenting names**: Variable names should be descriptive (e.g., `NCELLS` rather than `N`)
- **`IMPLICIT NONE`**: All Fortran subroutines must declare variables explicitly
- **MKS units**: Input and output variables must use standardized MKS units throughout the system
- **I/O at class-driver level**: All reads and writes should occur at the highest module level
- **Subroutine naming**: All subroutines must be named to prevent namespace conflicts

### Benchmark Testing Requirements

Contributors must validate their changes against established benchmark configurations:

- **Compiler tests**: Verify compilation with Intel Fortran, GNU Fortran, and Portland Group Fortran compilers
- **Processor configuration tests**: Test with multiple MPI configurations and single-processor runs
- **Model performance tests**: Demonstrate that changes do not introduce unexpected deviations in model output
- **Tools for comparison**: Use `m3diff` for quantitative differences, VERDI for spatial difference plots, and 1:1 scatter plots for concise result visualization

The standard benchmark dataset is the Southeast US 12km domain (July 1-14, 2016), distributed through CMAS.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L97-L200), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L127-L161)

## Bugfix Branch Management

After each major release, a corresponding `+` branch is created to accumulate bugfixes and minor improvements. These branches evolve continuously and are periodically tagged with version identifiers that include the merge date.

```mermaid
gantt
    title CMAQ v5.5+ Bugfix Release Timeline
    dateFormat  YYYY-MM-DD
    section Tagged Releases
    v5.5.0.1_19Mar2025 :milestone, 2025-03-19, 1d
    v5.5.0.2_13May2025 :milestone, 2025-05-13, 1d
    v5.5.0.3_11Jul2025 :milestone, 2025-07-11, 1d
```

Each tagged version is cumulative, containing all updates from previous tags. Users can clone a specific tagged version using:

```bash
git clone -b CMAQv5.5.0.3_11Jul2025 https://github.com/USEPA/CMAQ.git CMAQ_REPO
```

Or clone the continuously evolving bugfix branch:

```bash
git clone -b 5.5+ https://github.com/USEPA/CMAQ.git CMAQ55plus_REPO
```

Sources: [CMAQ_Bugfix_Branch.md](DOCS/CMAQ-Bugfix-Branch.md#L1-L15), [README.md](README.md#L52-L72)

## Documentation Requirements

Contributors must provide documentation artifacts alongside code changes:

- **Release Notes**: A developer-written note describing the motivation, algorithm, and impacts of the contribution
- **In-line code documentation**: Revision history at the top of each subroutine, including author, date, and nature of changes
- **Variable definitions**: In-line comments indicating units for all variables in subroutines and INCLUDE files
- **Technical references**: Complete citations to pertinent technical documents in comment lines
- **Peer-reviewed publication**: For new features, publication in a peer-reviewed journal before submission is encouraged

The documentation is version-controlled alongside the code within the `DOCS/` directory structure, which includes the User's Guide, Developer's Guide, Release Notes, and Tutorials.

Sources: [Code_Management.md](DOCS/Developers_Guide/Code_Management.md#L200-L230), [CMAQ_Dev_Guide.md](DOCS/Developers_Guide/CMAQ_Dev_Guide.md#L145-L155), [DOCS_README.md](DOCS/README.md#L1-L28)

## Build System and Configuration

The CMAQ build system uses the `bldmake` utility to generate compiler-specific Makefiles from text-based configuration files. The primary configuration script `config_cmaq.csh` manages compiler selection, library paths, and build options for all CMAQ components (CCTM, ICON, BCON, MCIP, post-processing tools).

```mermaid
flowchart TD
    A["config_cmaq.csh\nCompiler Selection"] --> B["bldmake Utility"]
    B --> C["Configuration File\n(e.g., CCTM_v55.cfg)"]
    C --> D["Generated Makefile"]
    D --> E["Executable"]
    
    subgraph "Supported Compilers"
        intel["Intel Fortran"]
        gcc["GNU Fortran"]
        pgi["PGI Fortran"]
    end
    
    intel -.-> A
    gcc -.-> A
    pgi -.-> A
```

Each Makefile is specific to a compiler and version. Users should maintain a consistent compute environment when compiling and running executables generated from the same Makefile. The CMAQ team recommends against modifying the generated Makefiles directly.

Sources: [config_cmaq.csh](config_cmaq.csh#L1-L80), [bldmake_README.md](UTIL/bldmake/README.md#L1-L10)

## Next Steps

To deepen your understanding of CMAQ development practices, continue to:

- **[Code Management and Style Guidelines](32-code-management-and-style-guidelines)** — Detailed Fortran coding standards, module design patterns, and the science process code template
- **[Compiler Configuration and Build System](4-compiler-configuration-and-build-system)** — Environment setup, library dependencies, and compilation procedures
- **[Parallel Implementation and Performance Optimization](33-parallel-implementation-and-performance-optimization)** — MPI configuration, domain decomposition, and performance tuning strategies