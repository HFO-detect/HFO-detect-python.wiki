## Coding ethics
When introducing a new feature please always include a link or citation of the original author who developed the method so that anyone who will use it can cite properly.

## Coding style
In all codes please follow the standard PEP8 style guide.

The following is mostly taken from [Vispy coding style](https://github.com/vispy/vispy/wiki/Code.%20Guide)

### Docstrings
Each element (methods, classes, properties) of the API should be documented, so that Sphinx can be used to automatically generate the API documentation. We shall follow numpy's docstring convention.

Each module should have a docstring that briefly describes its purpose.

### Naming conventions
* Functions (methods) are lower cases and use underscores: do_something()
* Classes too
* Class names are UpperCase
* Module names are lower cases without underscores

To help distinguish users between properties and methods, both should be carefully named: properties should clearly be nouns, methods should clearly be verbs. (i.e. - compute_LL())

### Code structure and comments
