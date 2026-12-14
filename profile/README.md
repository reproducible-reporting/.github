Data analysis, plotting and typesetting all happen on a computer,
yet reproducing or extending a publication still means redoing much of this work by hand.
With StepUp, you record the path from raw data to final manuscript or dataset
while doing the research, so that anyone can rerun it with a single command.
This gives you:

- **Single source of truth:** all figures, tables and files derive from the same sources.
- **Transparency:** every result can be traced back to the data and code that produced it.
- **Fast iterations:** after a change, only the affected steps are rerun.
- **Ready for deposit at any time:** the workflow cannot complete unless all its data is present.

StepUp consists of a core package and several domain-specific extensions:

| Package | Links | In a few words |
| ------- | ----- | -------------- |
| StepUp Core | [![repo](https://img.shields.io/badge/repo-997700)](https://github.com/reproducible-reporting/stepup-core) [![docs](https://img.shields.io/badge/docs-007711)](https://reproducible-reporting.github.io/stepup-core/) [![PyPI Version](https://img.shields.io/pypi/v/stepup)](https://pypi.org/project/stepup/) [![Conda Version](https://img.shields.io/conda/vn/conda-forge/stepup.svg)](https://anaconda.org/conda-forge/stepup) | Dynamic, Python-based build tool |
| StepUp Data | [![repo](https://img.shields.io/badge/repo-997700)](https://github.com/reproducible-reporting/stepup-data) [![docs](https://img.shields.io/badge/docs-007711)](https://reproducible-reporting.github.io/stepup-data/) [![PyPI Version](https://img.shields.io/pypi/v/stepup-data)](https://pypi.org/project/stepup-data/) [![pending](https://img.shields.io/badge/conda--forge-pending-cc4411)](https://github.com/conda-forge/staged-recipes/pull/36081) | Data exchange and archiving |
| StepUp Notebook | [![repo](https://img.shields.io/badge/repo-997700)](https://github.com/reproducible-reporting/stepup-notebook) [![docs](https://img.shields.io/badge/docs-007711)](https://reproducible-reporting.github.io/stepup-notebook/) [![PyPI Version](https://img.shields.io/pypi/v/stepup-notebook)](https://pypi.org/project/stepup-notebook/) [![pending](https://img.shields.io/badge/conda--forge-pending-cc4411)](https://github.com/conda-forge/staged-recipes/pull/36081) | Execute Jupyter notebooks as build steps |
| StepUp Report | [![repo](https://img.shields.io/badge/repo-997700)](https://github.com/reproducible-reporting/stepup-report) [![docs](https://img.shields.io/badge/docs-007711)](https://reproducible-reporting.github.io/stepup-report/) [![PyPI Version](https://img.shields.io/pypi/v/stepup-report)](https://pypi.org/project/stepup-report/) [![pending](https://img.shields.io/badge/conda--forge-pending-cc4411)](https://github.com/conda-forge/staged-recipes/pull/36081) | Build scientific reports and publications |
| StepUp Queue | [![repo](https://img.shields.io/badge/repo-997700)](https://github.com/reproducible-reporting/stepup-queue) [![docs](https://img.shields.io/badge/docs-007711)](https://reproducible-reporting.github.io/stepup-queue/) [![PyPI Version](https://img.shields.io/pypi/v/stepup-queue)](https://pypi.org/project/stepup-queue/) [![Conda Version](https://img.shields.io/conda/vn/conda-forge/stepup-queue.svg)](https://anaconda.org/conda-forge/stepup-queue) | Offload work to SLURM clusters |
