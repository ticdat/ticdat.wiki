[Data Integrity Example](5-Beginner-ticdat-data-integrity-example)

# pandas and ticdat

The examples that have been discussed so far all use `TicDat` data structures. As such, they represent a data table as a dictionary (technically, as a dict-of-dicts). I see two main advantages to this data format instead of a `pandas.DataFrame` representation.
 

1. Pure Python data structures strike me as more natural for the task of rendering a system-of-equations. MIP building typically involves iterating over one table, and cross-referencing each row with a subset of matching rows from another table. However, high frequency searches for individual rows is not a "pandonic" use of `pandas`. A bona-fide [pandas guru](https://github.com/jreback) is right on the money when he says "iterating over values is not idiomatic at all and completely non performant". While the performance hit associated with frequent `DataFrame` value specific look ups might not be a performance bottleneck, it is easily avoided by using dictionaries and `ticdat.Slicer`.   
1. `TicDat` objects (i.e. objects created by `TicDatFactory`) have enhancements that make table population easier than with either pure dictionary or a `pandas.DataFrame` representation of a table. Read more about this functionality [here](ticdat-defaultdict-enhancements). 
 

### Choices are great, and pandas is great.

That said, in general choices are great. Specifically `pandas` is great. If you want your `solve` subroutine to accept a pre-validated collection of `DataFrame` objects, then just use `PanDatFactory` instead of `TicDatFactory`.  

 * Here are some examples.
 * Be aware that row-duplicates are handled somewhat differently.
 * Its not a tough choice, you can easily convert the data.

### Further reading

[This](ticdat-is-not-pandas) page goes into more detail on this issue.  Also, the [amplpy](https://github.com/ticdat/ticdat/tree/master/examples/amplpy) examples are useful for seeing the same Gurobi based data sets rendered with `PanDatFactory`. You don't need to have `amplpy` installed to import the example files and play around with the data.  One thing to note is that since a `DataFrame` object is capable of loading redundant rows into memory, the duplicate row checks are performed as part of the `solve` function (using `PanDatFactory.find_duplicates`). With `TicDatFactory`, its impossible to load a duplicated row into a dictionary, and thus duplicate checking happens prior to data ingestion (with routines like `TicDatFactory.xls.find_duplicates`). 

Finally, the [iris](https://github.com/ticdat/ticdat/blob/master/examples/iris/iris.py) example demonstrates `PanDatFactory` playing nicely with `sklearn`, and the [datetime_solver](https://github.com/ticdat/ticdat/blob/master/examples/datetime/simple_datetime_solver.py) examples shows `PanDatFactory` working with `pandas.Timestamp`.
