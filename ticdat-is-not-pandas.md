It should be noted that `ticdat` is in no way meant to be a replacement to [pandas](https://github.com/pydata/pandas). The relationship between `ticdat` and `pandas` is two-fold. A developer can use `ticdat` as a way to enhance the power of `pandas`, or as an alternative to using `pandas` altogether.

### Enhancing the power of pandas

The `PanDatFactory` class implements a shim library that organizes `pandas.DataFrame` objects into a
predefined schema, and facilitates rich integrity checks based on schema defined rules. Essentially, `PanDatFactory` brings [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) style functionality to `pandas`. However, while traditional SQL databases block the storage of dirty data, the goal of `PanDatFactory` is to allow a broad range of data to be stored in a `PanDat` object, and then to provide bulk query routines to diagnose data integrity failures. 

### As an alternative to pandas

One of the goals of `ticdat` is to appeal to developers who want the data wrangling power of Python for situations where `pandas.DataFrame` objects are an awkward fit. For this purpose,  the `TicDatFactory` class can be used to create `TicDat` objects. Whereas `PanDat` renders tables as `pandas.DataFrame` objects, `TicDat` uses a dict-of-dicts format that can be easily understood by any programmer familiar with standard Python dictionaries. 

While it goes without saying that `pandas` is an incredible tool, a `DataFrame` isn't always the right tool for the job. Programmers should either write pandas code pandonically or use different data structures. One of the reasons [AMPL](https://en.wikipedia.org/wiki/AMPL) has proven to be so enduring is that it naturally captures the "iterate and slice" nature of the mathematical equations used to describe MIPs. When using the "iterate and slice" strategy with `DataFrame` tables and pure Python libraries like `gurobipy`, one is likely to deviate from [recommended](https://github.com/pandas-dev/pandas/issues/10695) pandas idioms. In addition to simply complying with community expectations, there are also [performance-based](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/notebooks/different_slicings.ipynb) reasons to prefer using `TicDat` and `Slice` objects for "iterate and slice" Python code. 

### Should I use TicDatFactory or PanDatFactory?

If you're building an optimization engine with `gurobipy` (or PuLP, or something similar) then `TicDatFactory` will likely be the best fit, for the reasons outlined above. On the other hand, `pandas.DataFrame` objects are generally useful for most machine learning tasks. Since `pandas` is so well known, you might simply find it easier to convince a team to standardize around `DataFrame` as the default representation of a table, and thus `PanDatFactory` will be a better fit. 

Finally, bear in mind that your choice of `TicDatFactory` or `PanDatFactory` is somewhat arbitrary, as there are built in routines for converting from `TicDat` to `PanDat` format, and vice-versa.