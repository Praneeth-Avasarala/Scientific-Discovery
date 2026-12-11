# Scientific Discovery Framework

> [!TIP]
> **Best Experience:** Open the [Interactive Project Web page](https://praneeth-avasarala.github.io/Scientific-Discovery/) in a **split tab** or side-by-side window so you can follow along with the repository code and documentation at the same time.

Scientific Research moves through an iterative loop:

```mermaid
block-beta
    columns 3
    space A["Observe / collect<br/>real-world data"] space
    space space space
    F["Plan next observation<br/>or experiment"] space B["Develop or refine<br/>hypothesis / model"]
    space center(("Research Loop")) space
    E["Infer parameters &<br/>assess hypothesis"] space C["Generate predictions &<br/>mock observations"]
    space space space
    space D["Compare predictions<br/>with observations"] space

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -- "Observe again" --> A

    style center fill:#e8eef5,stroke:#2b5b84,stroke-width:2px,color:#111111
```

This project is a Python toolkit motivated by making this loop easier to carry out and compare across experiments. It provides reusable workflow components for connecting data, preparation, predictions, inference, and run records, so researchers can change their scientific choices, understand how those choices affect results, assemble reproducible research workflows from
replaceable components. The framework supports the research process; researchers define and validate the science.

This project is early-stage. Researchers can replace or add components when
their workflow requires different methods. 

## What researchers can plug in

For a research problem, define or select:

- **Inputs:** local or acquired data, source/release details, and file
  identifiers or checksums when available.
- **Preparation:** parsing, unit conversion, sample selection, and the
  scientific quantities to compare.
- **Prediction:** a simulation, emulator, analytic model, or other forward
  calculation.
- **Inference:** a likelihood, uncertainty model, parameter space, and
  inference method appropriate to the question.

The framework connects these pieces through explicit Python interfaces and
records the effective source, preparation, model, inference, configuration,
and results for each run. It does not choose the scientific assumptions or
infer provenance the researcher has not supplied.

```text
experiment paths and settings
        -> inputs and source records
        -> prepared measurements
        -> researcher-supplied forward model
        -> inference component
        -> posterior artifact + run_record.json
```

<details>

<summary><h2>Package map<h2></summary>

```text
science_workflow/
├── acquisition/  source registry, selection plans, and retrieval adapters
├── data/         readers and normalized scientific data models
├── forward/      simulation-backed prediction components
├── inference/    likelihoods and inference implementations
├── analysis.py   reusable grid-analysis runner
├── plotting.py   useful plotting functions to visualize data
├── holdout.py    simulation holdout utility
├── paths.py      experiment path configuration
└── provenance.py structured run provenance models


examples/  
├── prepare_camels_sparc.py  CAMELS/SPARC preparation pipeline
├── run_camels_sparc.py      CAMELS/SPARC inference pipeline
└── synthetic_demo.py        generated-data workflow demonstration
```

The package-level exports are collected in `cosmology_workflow/__init__.py` and
the component folders' `__init__.py` files. Import those public names for
normal use; source-specific modules remain available when an implementation
detail or provider-specific option is needed. The repository-level
`examples/` directory contains runnable research pipelines and is separate
from the reusable library components.


The package is designed to grow from concrete use cases. Add or replace the
component that matches your research need, keep assumptions explicit, and
record the effective choices so runs can be compared and reproduced.

</details>


