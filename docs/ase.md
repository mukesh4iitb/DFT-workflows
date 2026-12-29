# ASE / ASR / vasp-ase

[← Tools list](../README.md) | [Tools reviews](tools-reviews.md)

| Tool | What it does | Links |
|---|---|---|
| **ASE** | Python toolkit to build, run and analyse atomistic simulations through a common interface to many codes | [Code](https://gitlab.com/ase/ase), [Docs](https://ase-lib.org) |
| **ASR** | Ready-made calculation recipes built on ASE | [Code](https://gitlab.com/asr-dev/asr), [Docs](https://asr.readthedocs.io) |
| **vasp-ase** | Python interface to VASP through ASE, by the Kitchin group: parameter presets, workflow recipes, analysis tools, and local, SLURM and Kubernetes runners. Alpha software: not yet ready for production use | [Code](https://github.com/jkitchin/vasp), [Docs](https://kitchingroup.cheme.cmu.edu/vasp/) |

## Tutorials

- [vasp-ase notebooks](https://github.com/jkitchin/vasp/tree/master/docs/tutorials): 21 Jupyter notebooks, from basic energies to advanced topics
- [dft-book by John Kitchin](https://github.com/jkitchin/dft-book): ASE with VASP
- [dft-book-espresso by John Kitchin](https://github.com/jkitchin/dft-book-espresso): ASE with Quantum ESPRESSO, on Google Colab (two lessons, last updated in 2020)
- Atomistic simulation with ASE, by Matlantis:
  - [atomistic-simulation-tutorial](https://github.com/matlantis/atomistic-simulation-tutorial) (needs Matlantis access)
  - [Google Colab version](https://github.com/matlantis/atomistic-simulation-tutorial-colab) (free calculators, fewer chapters)

## Videos

- [Introduction to ASE and ASR by Kristian Sommer Thygesen](https://www.youtube.com/watch?v=lJX6YABbB7Q)
- [Demonstration of ASE and ASR by Ask Larsen](https://www.youtube.com/watch?v=DhAMoJv8M_o)

## Slides

ASE v4 preview, from the CECAM ASE workshop, June 2026, by Elena Gelžinytė:

- [Developments of the Atoms–Calculator Interface](../slides/ase_workshop.atoms_calculator.elena.v1.1-1781683911.pdf)
- [ASE v4 Interface: A Cookbook](../slides/v4_cookbook.17.06.26-1781699840.pdf)

## References

1. **ASE**: A. H. Larsen, J. J. Mortensen, J. Blomqvist, *et al.*, "The atomic simulation environment—a Python library for working with atoms", *Journal of Physics: Condensed Matter* **29**, 273002 (2017). [doi:10.1088/1361-648X/aa680e](https://doi.org/10.1088/1361-648X/aa680e)
2. **ASE** (original paper): S. R. Bahn and K. W. Jacobsen, "An object-oriented scripting interface to a legacy electronic structure code", *Computing in Science & Engineering* **4**(3), 56–66 (2002). [doi:10.1109/5992.998641](https://doi.org/10.1109/5992.998641)
3. **ASR**: M. Gjerding, T. Skovhus, A. Rasmussen, *et al.*, "Atomic Simulation Recipes: A Python framework and library for automated workflows", *Computational Materials Science* **199**, 110731 (2021). [doi:10.1016/j.commatsci.2021.110731](https://doi.org/10.1016/j.commatsci.2021.110731)
4. **vasp-ase** (software): J. R. Kitchin, "vasp: an ASE-compliant Python interface to VASP", version 2.0.0 (2026). [github.com/jkitchin/vasp](https://github.com/jkitchin/vasp)
