In this repository we enforce the following coding standards.

## Tools

### Pylint

In this project we use [Pylint](https://pypi.org/project/pylint/) as Linter with the following configuration:


    [MESSAGES CONTROL]
    disable=
      too-many-arguments,
      too-many-locals,
      too-many-return-statements,
      too-many-branches,
      too-many-instance-attributes,
      too-many-statements,
      duplicate-code,
      logging-not-lazy,
      consider-using-f-string,
      fixme,
      import-error,
      unspecified-encoding,
      too-few-public-methods,
      import-outside-toplevel,
      no-name-in-module,
      unexpected-keyword-arg,
    
    [FORMAT]
    max-line-length=120
    indent-string='    '
    init-import=yes
    
    [REFACTORING]
    max-nested-blocks=6

    [MASTER]
    ignore=setup.py
    ignore-paths=^tracex_project/extraction/migrations/.*$,
    ignore-patterns=__init__.py
    
    [DESIGN]
    max-parents=10


In our project we're following the PEP 8 coding standard for python (https://peps.python.org/pep-0008/).

This includes:
* snake_case variable names
* snake_case() function names
* import order and format
* paranthese usage
* commas at the end of list elements (i.e. list = [1,2,3,])
* Docstrings
* ...

We have made minimal modifications for our project for improved readability and ease of use. The modifications are the extension of line length to 120 characters and the preffered use of tabs over spaces.

The correct usage is ensured by Pylint as a GitHub action that runs after every code push (https://github.com/bptlab/TracEX/actions/workflows/pylint.yml).

Additionally, to have less formatting problems in our files, we're using Pre-Commit with ``end-of-file-fixer`` and ``trailing-whitespaces`` alongside ``black`` (https://pre-commit.com/).