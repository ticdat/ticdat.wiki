[Data Integrity Example](5-Beginner-ticdat-data-integrity-example)

# pandas and ticdat

The examples that have been discussed so far all use `TicDat` data structures. As such, they represent a data table as a dictionary (technically, as a dict-of-dicts). Some people find dict-of-dicts representation convenient for the idioms associated with Mixed Integer Programming. Moreover, when writing data into the solution tables, `TicDat` provides some `defaultdict`-esque [enhancements](ticdat-defaultdict-enhancements) that might make your code cleaner.
 
That said, `pandas` is an incredibly popular and powerful data library. If you want a `pandas.DataFrame` to be the default representation of a table, then you can just use `PanDatFactory` instead of `TicDatFactory`. Here are a few examples of engines that use `ticdat` this way.
   * For a MIP example, see [netflow_pd.py](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/netflow/netflow_pd.py).
   * The [iris.py](https://github.com/ticdat/ticdat/blob/master/examples/iris/iris.py) example shows `PanDatFactory` connecting through to the widely used `sklearn` package 
   for machine learning.
   * The [simple_datetime_solver.py](https://github.com/ticdat/ticdat/blob/master/examples/datetime/simple_datetime_solver.py) engine demonstrates how `PanDatFactory` can validate and munge timestamp
   data.
   
Bear in mind that you don't need to spend a lot of mental energy choosing between `TicDatFactory` and `PanDatFactory`. 
`ticdat` also makes it very easy to convert the data tables between `DataFrame` and dict-of-dicts. Specifically, the `TicDatFactory.copy_to_pandas` and `PanDatFactory.copy_to_tic_dat` subroutines make it easy to switch between a dict-of-dicts and `DataFrame` representation of tabular data.

One thing to note is that since a `DataFrame` object is capable of loading redundant rows into memory, the duplicate row checks are performed as part of the `solve` function (using `PanDatFactory.find_duplicates`). With `TicDatFactory`, it's impossible to load a duplicated row into a dictionary, and thus duplicate checking happens prior to data ingestion (with routines like `TicDatFactory.xls.find_duplicates`). 

[This](ticdat-is-not-pandas) page goes into more detail on the relationship between `ticdat` and `pandas`.  



