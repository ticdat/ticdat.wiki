[Data Integrity Example](5-Beginner-ticdat-data-integrity-example)

# pandas and ticdat

The examples that have been discussed so far all use `TicDat` data structures. As such, they represent a data table as a dictionary (technically, as a dict-of-dicts). I see two main advantages to this data format instead of a `pandas.DataFrame` representation. 
1. Pure Python data structures "flow" naturally with the task of rendering a system-of-equations in Python. To use `pandas` "pandonically", you really shouldn't look up individual rows based on index with high frequency. Although I'm a bit embarrassed by my own personal contributions to [this](https://github.com/pandas-dev/pandas/issues/10695) thread, a bona-fide [pandas guru](https://github.com/jreback) is right on the money when he says "iterating over values is not idiomatic at all and completely non performant". So if iterating over values is the fundamental way you want to code, then your data tables should be in dictionaries (or perhaps lists) and not `DataFrame` objects.
1. Because `TicDatFactory` defines default values for data fields, the solution data structure is effectively a [defaultdict](https://docs.python.org/2/library/collections.html#defaultdict-examples). Because `TicDatFactory` knows the number of data fields, it can intercept the `=` statement and make sense out of a data row assignment that doesn't explicitly list the field names. For an example of the former, see how `sln.load_amount_summary` is populated in [metrorail.py](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/metrorail/metrorail.py). For an example of the latter, see `sln.parameters['Total Cost'] = ` in [diet.py](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/diet/diet.py). The net effect of enhancements like this is that populating a solution data structure from a MIP result seems easier (at least to me) when using `TicDat`. 
   1. This bullet is itself worthy of a [deep dive](ticdat-defaultdict-enhancements). 

### Choices are great, and pandas is great.

That said, in general choices are great. Specifically `pandas` is great. One of the design goals of `ticdat` was to help data scientists who wanted to code  with Python, but didn't want to learn `pandas`. As it happens, I'm not sure that is a very large audience. For whatever reason, the data scientists I encounter seem more likely to be intimidated by `if __name__ == "__main__"` than by `pandas.DataFrame.join`.  This surprised me, and explains why it took me a little while to create `PanDatFactory`. That said, even before `PanDatFactory` was introduced, `ticdat` functionality was still useful for more traditional ML applications, via the `copy_to_pandas` subroutine. 

### Further reading

[This](ticdat-is-not-pandas) page goes into more detail on this issue.  Also, the [amplpy](https://github.com/ticdat/ticdat/tree/master/examples/amplpy) examples are useful for seeing the same Gurobi based data sets rendered with `PanDatFactory`. You don't need to have `amplpy` installed to import the example files and play around with the data.  One thing to note is that since a `DataFrame` object is capable of loading redundant rows into memory, the duplicate row checks are performed as part of the `solve` function (using `PanDatFactory.find_duplicates`). With `TicDatFactory`, its impossible to load a duplicated row into a dictionary, and thus duplicate checking happens prior to data ingestion (with routines like `TicDatFactory.xls.find_duplicates`). 

Finally, the [iris](https://github.com/ticdat/ticdat/blob/master/examples/iris/iris.py) example demonstrates `PanDatFactory` playing nicely with `sklearn`, and the [datetime_solver](https://github.com/ticdat/ticdat/blob/master/examples/datetime/simple_datetime_solver.py) examples shows `PanDatFactory` playing nicely with `pandas.Timestamp`.

### Beyond further - the Tidy, Tested, Safe bootcamp course

To read more about this, start [here](https://github.com/ticdat/tidy_tested_safe/wiki). The goal would be to teach you how to move from simple one file examples, like we discussed in the 6 wiki pages you just read, to a real production ready Github repo, like [this].(https://github.com/ticdat/tts_diet).
