# DFT-workflows

Tools for setting up, running and managing density functional theory (DFT) workflows. For papers that discuss and compare these tools, see the [tools review articles](docs/tools-reviews.md).

## Tools

| # | Tool | What it does |
|---|---|---|
| 0 | **[VaspWorks](https://github.com/mukesh4iitb/VaspWorks)** | Menu-driven shell scripts for VASP: input generation, looping calculations to completion, and post-processing |
| 1 | **[pymatgen](docs/pymatgen.md)** | Python library for materials analysis: handles structures and molecules, reads and writes files for VASP and other codes, and analyses phase diagrams and band structures.<br>**Use it to** prepare inputs and analyse results; it does not run jobs itself |
| 2 | **[atomate / atomate2 / jobflow / jobflow-remote / FireWorks](docs/atomate.md)** | A family of workflow tools: atomate2 (successor to atomate) provides ready-made materials science workflows, jobflow is the library they are written in, and jobflow-remote or FireWorks runs them.<br>**Use it to** run standard calculations across many materials |
| 3 | **[ASE / ASR / vasp-ase](docs/ase.md)** | ASE is a Python toolkit to build, run and analyse atomistic simulations through a common interface to many codes; ASR adds ready-made calculation recipes on top, and vasp-ase (alpha) is a dedicated VASP interface for ASE.<br>**Use it to** script simulations in Python and switch easily between codes |
| 4 | **[AiiDA](docs/aiida.md)** | Workflow manager that records the full provenance of data and calculations; codes are supported through plugins.<br>**Use it to** run workflows whose every step can be traced and reproduced |
| 5 | **[pyiron](docs/pyiron.md)** | Integrated development environment for computational materials science, used mainly from Jupyter notebooks.<br>**Use it to** build, run and analyse simulations interactively in one place |
