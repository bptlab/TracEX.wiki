In our project we're following the PEP 8 coding standard for python which includes regulations about i.e. docstrings, code-format and imports (https://peps.python.org/pep-0008/).
We have made minimal modifications for our project for improved readability and ease of use. The modifications are the extension of line length to 120 characters and the preffered use of tabs over spaces.

The correct usage is ensured by Pylint as a GitHub action that runs after every code push (https://github.com/bptlab/TracEX/actions/workflows/pylint.yml).

Additionally, to have less formatting problems in our files, we're using Pre-Commit with ``end-of-file-fixer`` and ``trailing-whitespaces`` alongside ``black`` (https://pre-commit.com/).