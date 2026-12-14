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

| Package | Repo | Docs | PyPI | conda-forge | In a few words |
| ------- | ---- | ---- | ---- | ----------- | ------- |
| StepUp Core | [repo](https://github.com/reproducible-reporting/stepup-core) | [docs](https://reproducible-reporting.github.io/stepup-core/) | [![PyPI Version](https://img.shields.io/pypi/v/stepup)](https://pypi.org/project/stepup/) | [![Anaconda Version](https://anaconda.org/conda-forge/stepup/badges/version.svg)](https://anaconda.org/conda-forge/stepup) | Dynamic, Python-based build tool |
| StepUp Data | [repo](https://github.com/reproducible-reporting/stepup-data) | [docs](https://reproducible-reporting.github.io/stepup-data/) | [![PyPI Version](https://img.shields.io/pypi/v/stepup-data)](https://pypi.org/project/stepup-data/) | [pending](https://github.com/conda-forge/staged-recipes/pull/36081) | Data exchange and archiving |
| StepUp Notebook | [repo](https://github.com/reproducible-reporting/stepup-notebook) | [docs](https://reproducible-reporting.github.io/stepup-notebook/) | [![PyPI Version](https://img.shields.io/pypi/v/stepup-notebook)](https://pypi.org/project/stepup-notebook/) | [pending](https://github.com/conda-forge/staged-recipes/pull/36081) | Execute Jupyter notebooks as build steps |
| StepUp Report | [repo](https://github.com/reproducible-reporting/stepup-report) | [docs](https://reproducible-reporting.github.io/stepup-report/) | [![PyPI Version](https://img.shields.io/pypi/v/stepup-report)](https://pypi.org/project/stepup-report/) | [pending](https://github.com/conda-forge/staged-recipes/pull/36081) | Build scientific reports and publications |
| StepUp Queue | [repo](https://github.com/reproducible-reporting/stepup-queue) | [docs](https://reproducible-reporting.github.io/stepup-queue/) | [![PyPI Version](https://img.shields.io/pypi/v/stepup-queue)](https://pypi.org/project/stepup-queue/) | [![Anaconda Version](https://anaconda.org/conda-forge/stepup-queue/badges/version.svg)](https://anaconda.org/conda-forge/stepup-queue) | Offload work to SLURM clusters |
