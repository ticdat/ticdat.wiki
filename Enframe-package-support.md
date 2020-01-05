Enframe can support basic packages via the Ticdat upload button shown [here](Enframe-and-ticdat). The goal with Enframe package support was to remain consistent with Python best practices, while also providing a package support mechanism that would not intimidate developers new to Python.

### Package overview

A package is the highest level of code abstraction in Python. Technically, every .py file is itself a module. A package is a directory that allows a collection of .py files to be organized into a directory and to function as if it was a single, large, .py file. 

Packages like `pandas` or `ticdat` itself are given additional code so that they can be installed via `pip` commands and distributed as .whl (aka "wheel") files. Rather than ask data scientists to go through these additional steps, Enframes Ticdat upload only looks for a .zip file that has archived the package directory.

### Specific steps

Put your .py files into a directory that has your package name. Be sure to add a `__init__.py` file that exposes the required components. An example of such a file, for a package named "diet" that had the files "schemas.py" and "solve_code.py" would be as follows.
```
from diet.schemas import input_schema, solution_schema
from diet.solve_code import solve
__all__ = ["input_schema", "solution_schema", "solve"]
```