Enframe can support basic packages via the Ticdat upload button shown [here](Enframe-and-ticdat). The goal with Enframe package support was to remain consistent with Python best practices, while also providing a package support mechanism that would not intimidate developers new to Python.

### Package overview

A package is the highest level of code abstraction in Python. Technically, every .py file is itself a module. A package is a directory that allows a collection of .py files to be organized into a directory and to function as if it was a single, large, .py file (more specifically, an entire directory of files can present as a module).

Packages like `pandas` or `ticdat` itself are given additional code so that they can be installed via `pip` commands and distributed as .whl (aka "wheel") files. Rather than ask data scientists to go through these additional steps, the Enframe Ticdat upload only looks for a .zip file that has archived the package directory.

### Specific steps

Put your .py files into a directory that has your package name. Be sure to add a `__init__.py` file that exposes the required components. An example of such a file, for a package named "diet_simple_package" that had the files "schemas.py" and "solve_code.py" would be as follows.
```
from diet_simple_package.schemas import input_schema, solution_schema
from diet_simple_package.solve_code import solve
__all__ = ["input_schema", "solution_schema", "solve"]
```

In addition to the `__init__.py` file, it is very likely that your package will want a `__main__.py` file as well. This is because your package should have a command line interface, consistent with the sort of command line interface the `ticdat` example files have. (Note that packages like `pandas` or `gurobipy` don't have an obvious way to launch from the command line and thus don't need `__main__.py`). 

To continue with our diet example, the `__main__.py` file would look like this.

```
from ticdat import standard_main
from diet_simple_package import input_schema, solution_schema, solve
if __name__ == "__main__":
    standard_main(input_schema, solution_schema, solve)
```

This would allow your diet package to be launched from the command line like this.

```
python -m diet_simple_package -i diet_sample_data -o diet_solution_data
```

Here I am assuming there is a directory called diet_simple_package that has the .py files in it (to include the `__main__.py`) and a directory called diet_sample_data that has the .csv input files. The solution will be written out to .csv files in the diet_solution_data directory, which `ticdat` will create as needed.

You can see an example of this file structure [here](https://github.com/ticdat/ticdat/tree/develop/examples/expert_section/diet_simple_package).

### Caveat

The current Enframe package support extends only one-tier package directories. That is to say, you can create a package directory named diet_simple_package, and you can put files like `__init__.py`, `__main__.py`, `schemas.py`, `solve.py` etc. in that directory. But you cannot create a sub-directory within the diet_simple_package directory and then upload that package to Enframe as a .zip file. The functionality to support nested sub-directories will be added at some point in the future, but even one tier-package directories offer a significant improvement to the organization of large bodies of code when compared the limitation of a  single .py file.

