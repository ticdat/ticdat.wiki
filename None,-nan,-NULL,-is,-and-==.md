## Terminology

* `None` - this is a Python keyword. `None` is only equal to itself. 
* `nan` (aka `float("nan")`) Short for "not a number". Python implementation of [NaN](https://en.wikipedia.org/wiki/NaN).
* NULL - this is a [SQL keyword](https://en.wikipedia.org/wiki/Null_(SQL)). It has no direct representation in Python, and thus you might end up with `None` or `nan` depending on what you are doing. 
    * `pandas` is especially fond of using `nan` instead of `None`. The more generic `pandas.isnull` routine will nicely return `True` for both `nan` and `None`. 

Semantically, `nan` is similar  to NULL in this important (and sometimes confusing) way. 
* In Python, there is no way to get something like `float("nan") == float("nan")` to evaluate to `True`. 
* In SQL, similarly, NULL data cells will behave as if they are not equal to each other with respect to joins. 

## ticdat specific issues. 

`ticdat` lets you define a field type as `nullable=True` with `set_data_type`. If this field contains `None`, and `nullable=False`, then a data type failure is reported. Assuming you have `pandas` installed, then a value of `nan` will be flagged as an error for a `nullable=False` field. 

`TicDatFactory` readers consistently create `None` when reading NULL in a database. `PanDatFactory` readers will follow the behavior of `pandas`, which is to create `nan` for PostGres and `None` for SQLite.

In general








