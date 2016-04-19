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
Each module should contain clearly differentiated sections: imports, classes, functions. PEP8 recommendation is this:

`   
    # -------------------------------------------------  
    # Code section  
    # -------------------------------------------------  
`

The imports section should always be the first one and the imports sohuld be in the following order:
* native Python modules
* third-party modules (numpy, scipy, etc.)
* pyhfo-detect modules

Docstring of the module should be before the import section.

Subsections in classes and functions will be done like this:
`    
    class A(object):
        """Docstring..."""

        # Foo methods
        # -----------
        def foo1(self):
            pass

        def foo2(self):
            pass


        # Bar methods
        # -----------
        def bar1(self):
            pass
`

Comments should always start with a capital letter and end with a dot:
`    
       # We do this because we need to.\n
       self.do_this()
`