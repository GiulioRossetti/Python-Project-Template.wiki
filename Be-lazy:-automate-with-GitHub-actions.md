## GitHub actions

> GitHub Actions makes it easy to automate all your software workflows, now with world-class CI/CD. Build, test, and deploy your code right from GitHub. Make code reviews, branch management, and issue triaging work the way you want.

The idea behind [GitHub actions](https://github.com/features/actions) is to automate all those pipelines that need to be executed when specific event(s) happen (e.g., git push, issue merge, package release creation, on demand).

In this template project a few simple actions are provided to cope with classic repetitive tasks:
- packaging and testing (pip|conda)
- package distribution (pip|conda)
- Check code formatting (with black)
- Check code quality (CodeQL)

We will not discuss here the syntax of the actions files in details (you can find them in the `.github/workflows` folder): conversely, we'll focus on *what* exactly they automate and how to configure your GitHub project to make them work.

Whenever an action fails you'll receive an email with all details of the error, thus allowing for double check the detected issue(s) and address them.

### Packaging & Testing 

Packaging and testing pipelines focuses on:
- generating the pip|conda installable package starting from your repository (leveraging the appropriate configuration files);
- run the unit tests to ensure that everything works as expected;
- run codecoverage to understant to what extent the unit test you designed are able to cover the lines of code of your project.

This last part is particularly usefull to understand if your test are able to cover all/most fringe cases or to identify those lines of code that are never executed and check for their consistency.

#### With Conda…

`anaconda-package.yml`: it defines the "Python Package using Conda" action (available from the **Actions** menu of your repository). In our example it is executed only "on demand" by calling it from the GitHub interface.

#### … and with PyPi

`package-test-coverage.yml`: it defines the "Package Test and Coverage (on Ubuntu)" action (available from the **Actions** menu of your repository). In our example it is executed: "on demand" by calling it from the GitHub interface; whenever a git push affect the main branch; whenever a pull request is merged in the main branch.

### Distributing packages

Package distribution is usually performed either *on demand* or when a new release of the package is created on GitHub.
The actions involved:
- generate the package (for the selected platform);
- run the unit test;
- publish the package (on the selected plarform).

#### With Conda…

`anaconda-publish.yml`: it defines the "Upload Python Package to personal Anaconda channel" action (available from the **Actions** menu of your repository).

To setup the action:
- Create an [Anacoda account](https://anaconda.org/account/login).
- Get an Anaconda token (with read and write API access) at **anaconda.org/USERNAME/settings/access**
- Go to the GitHub project settings and add a new secret named ANACONDA_TOKEN and paste the token as value. 
- Finally, go to the project settings and enable the GitHub Actions.

The package will be made available on your personal channel (you can access its web interface from https://anaconda.org/USERNAME/dashboard.

To install a conda package from a personal channel from the command line just write:

```bash
conda config --add channels USERNAME
conda install package_name
```

#### … and with PyPi

`pip-publish.yml`: it defines the "Upload Python Package to PyPI (and TestPyPI)" action (available from the **Actions** menu of your repository).

To setup the action:
- Create a [PyPi](https://pypi.org/) account;
- Create a new project pushing manually your handmade pip package to PyPi (using [twine](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/));
- Create a new PyPi token (from the project configuration section on PyPi) and copy it;
- Go to the GitHub project settings and add a new secret named `PYPI_API_TOKEN` and paste the PyPi token as value; 
- Finally, go to the project settings and enable the GitHub Actions. 

(Optional) to setup the action for PyPi testing:
- Create a [PyPi test](https://test.pypi.org/) account;
- Repeat the previous instruction saving the newly generate token in `TEST_PYPI_API_TOKEN`.

Once the package has been uploaded to PyPi it can be installed with

```bash
pip install package_name
```

Conversely, to install from PyPi test

```bash
python -m pip install --index-url https://test.pypi.org/simple/ package_name
```

Finally, remember that pip can also be used to install python projects having a `setup.py` configuration files directly from GitHub

```bash
pip install git+https://github.com/USERNAME/repository_name.git
```

### Enforce code stile (Black)

`black.yml`: it defines the "Black code formatter check" action (available from the **Actions** menu of your repository).

This action check wheter you code is properly formatted with black, if not fails and provide you an error.

### Check code quality (CodeQL)

`codeql-analysis.yml`: it defines the "CodeQL" action (available from the **Actions** menu of your repository).

This action leverage CodeQL to check code quality (e.g., unused variables, dead if-else branches, repeated codelines...).
It needs to be properly configured with the [CodeQL service](https://codeql.github.com/).