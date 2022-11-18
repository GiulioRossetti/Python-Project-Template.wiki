The provided template is intended to support the development of simple python packages.
Indeed, the proposed structure can be freely changed to better adapt to each project specificity: just consider it as a (tested) starting point to simplify an initial setup.

Here’s the minimal structure (at folder level, plus a few configuration files):

```bash
├── .github
│   ├── ISSUE_TEMPLATES
│   ├── workflows
├── conda
├── docs
├── package_name
│   ├── algorithms
│   ├── classes
│   ├── readwrite
│   ├── test
├── setup.py
├── README.md
├── requirements*.txt
├── environment.y’all
├── LICENSE
├── MANIFEST.in
├── .coveragerc
├── .readthedocs.yaml
└── .gitignore

```

In detail:
- `.github/workflows `: contains all the GitHub actions configuration files. An action is a set of instructions that needs to be triggered when a specific precondition verifies (e.g., packaging when a new release is created, check tests on push/demand);
- `.github/ISSUE_TEMPLATES`: templates for open issues issues, etc. etc.;
- `conda/`: configuration files needed to generate Anaconda package from the project (dependencies, pre/post actions…);
- `docs/`: python configuration (and markdown files) for generating sphinx configuration starting from docstrings;
- `package_name/*`: source folders organized to cover different functionalities exposed by the project;
- `package_name/test/`: unittests for the package functionalities;
- `setup.py`: setuptools entry point describing how to generate PyPi packages (installable using pip);
- `requirements*.txt` | `environments.yaml`: packaging dependencies (for Pypi|Conda);
- `README.md` | `LICENSE` | `MANIFEST.md`: textual files describing project aim|license|description files list;
- `.coveragerc`: selection of folders to check for unittest code coverage;
- `.readthedocs.yaml`: configuration files needed from ReadTheDocs to upload project documentation on their servers.

## Code organization

A rational organization of a package in coherent sub-modules have a double positive effect:
- it allows the maintainer to keep the package logic clean;
- it allows users/contributors to better understand the design choices of the package author.

Indeed, this topic is particularly tied to each project and developer sensibility: however, my experience (highly impacted by imperative and OOP programming paradigm) suggested that the module structure exemplified in this template project works just fine for small to medium size projects.

In particular, the current project identifies four sub-modules:
- `classes`: collecting the object that abstract the data used by library functions/method (e.g., classes and data classes);
- `algorithms`: sub-module specifying the package functionalities (to be further structured in semantically coherent files collecting related functions);
- `readwrite`: sub-module dedicated to input/output functions and data transformation (e.g., how to save/load package objects from file(s);
- `test`: unittests script to check the behavior of package functionalities and perform automatic regression analysis when functions/methods implementations are updated/modified.

Most importantly, structuring a package in sub-modules allow for a fine-grained definition of import rules for different package functionalities through nested [`__init__.py`](https://towardsdatascience.com/understanding-python-imports-init-py-and-pythonpath-once-and-for-all-4c5249ab6355?gi=ffb17dd5802f).  

#### Entity and functions/method access: `__init__.py` 

## Unittests: is your code doing what you designed it to do?

