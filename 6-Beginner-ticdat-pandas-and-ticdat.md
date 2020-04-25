[Data Integrity Example](5-Beginner-ticdat-data-integrity-example)

# pandas and ticdat

The examples that have been discussed so far all use `TicDat` data structures. As such, they represent a data table as a dictionary (technically, as a dict-of-dicts). I see two main advantages to this data format.
1. It "flows" naturally with rendering a system-of-equations in Python.
1. Because `TicDatFactory` defines default values for data fields, the solution data structure is effectively a [defaultdict](https://docs.python.org/2/library/collections.html). Also, because `TicDatFactory` knows the number of data fields, it can intercept the `=` statement and make sense out of a data row assignment that doesn't explicitly list the field names. For an example of the former, see how `sln.load_amount_summary` is populated in [metrorail.py](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/metrorail/metrorail.py). For an example of the latter, see `sln.parameters['Total Cost'] = ` in [diet.py](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/diet/diet.py)