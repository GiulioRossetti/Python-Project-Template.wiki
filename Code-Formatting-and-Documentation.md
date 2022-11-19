## Make it Black!

Writing code is a form of art: ensure that others can read your code as easily as possible, starting from adopting a standard readable formatting.

Fortunately, `Black` is designed to simplify your life and automate code reformatting. 

#### Installation
[`Black`](https://github.com/psf/black) can be installed by running `pip install black`. It requires Python 3.7+ to run.
If you want to format Jupyter Notebooks, install with `pip install 'black[jupyter]'`.

#### Usage

Write your code, test it and, before pushing it to your GitHub repository reformat it.
To get started right away with sensible defaults just open a command line and write:

```sh
black {source_file_or_directory}
```

Moreover, you can run `Black` as a package if running it as a script doesn't work:

```sh
python -m black {source_file_or_directory}
```

That’s it 5 only a 5-seconds tasks to improve the readability of your code (and if you’re not a command line fan, `Black` is also fully integrated in most Python IDE). 

## Sphinx documentation from docstrings

Writing code is not enough (unless you’re the only expected user of your code and you plan not to update it at all).
Documentation is a real deal: the only problem is that it usually took time to setup and organize.

**Solution:** just enrich your code with structured comments describing its functionalities and magic will do the rest.

In this wiki we discuss the basis of [`sphinx`](https://github.com/sphinx-doc/sphinx) one of the several documentation engines for python projects.

To get ready just install the needed packages:

```bash
pip install sphinx sphinx_rtd_theme mock
```

#### Docstrings: reStructuredText

[reStructuredText](https://docutils.sourceforge.io/rst.html) is an easy-to-read, what-you-see-is-what-you-get plaintext markup syntax and parser system. It is useful for in-line program documentation (such as Python docstrings), for quickly creating simple web pages, and for standalone documents. 

The primary goal of reStructuredText is to define and implement a markup syntax for use in Python docstrings and other documentation domains, that is readable and simple, yet powerful enough for non-trivial use.

To integrate it in your code just use the simple syntax and fields shown in the official documentation when describing the behavior of your functions as in the following example:

```python

def to_json(profiles: Profiles) -> str:
    """
    Convert the Profiles object to JSON.

    :param profiles: The Profiles object to convert.
    :return: The JSON string.

    :Example:
    >>> from package_name import Profiles, Profile
    >>> from package_name.readwrite import *
    >>> pls = Profiles()
    >>> pls.add_profile(Profile("John", 20, "M"))
    >>> pls.add_profile(Profile("Jane", 25, "F"))
    >>> pls.add_profile(Profile("Jack", 22, "M"))
    >>> json_str = to_json(pls)
    """
    return json.dumps(profiles.__dict__())
```

Documentation specifies function rationale, its required inputs, its expected outputs and a simple example of usage.
All those information will be automatically integrated within the documentation pages (still written in reStructuredText format) by the `sphinx` engine. For a working example refer to the `docs/*.rst` files.


#### Configure Sphinx

#### Generate documentation

To generate the documentation locally (after having installed ``sphinx``, ``sphinx_rtd_theme`` and ``mock`` using **pip**) move to the ``docs`` folder and run:

```bash 
make html
```

To clean the generated documentation run:

```bash 
make clean
```

A new folder docs/build will be generated containing the html files of the package documentation.

#### Distribute documentation (on ReadTheDocs)

The main step for deploying your project documentation on ReadTheDocs are the following:

- Configure the `.readthedocs.yaml` configuration file (spacifying the which `requirements` files the service needs to use when installing the package and where to find the sphinx configuration file;
- Check the `docs/conf.py` sphinx configuration file (with particular care to the dependencies to `mock`);
- Create a [ReadTheDocs](https://readthedocs.org/) account and import the GitHub repository of your project (it needs to be a *public* one); 
- Check that the configuration on the readthedocs website for your project make sense (i.e., when to build the documentation, which `requirement` file to use...);
- If everything is correctly set, the documentation will be automatically updated whenever a new push on the main branch takes place.

The most common errors you'll be facing will be due to a wrong setup of your `docs/conf.py` file.
Among them, a classic family of errors is tied to the failed generation of the documentation due to dependencies that cannot be satisfied when installing your package from the repository. 

ReadTheDocs needs to be able to locally install your package and its dependency to run sphinx and generate documentation starting from docstring: however, some of the dependencies your package relies on (mainly ones with C/C++ bindigs) might be installed by the service due to some configuration limitation. 
To overcome this issue you can `mock` such packages by listing them in the `MOCK_MODULES` variable exposed in `docs/conf.py`. 
For more details on mock here's the official [documentation](https://docs.python.org/3/library/unittest.mock.html).
