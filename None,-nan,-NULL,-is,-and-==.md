## Terminology

* `None` - this is a Python keyword. `None` is only equal to itself. 
* `nan` (aka `float("nan")`) Short for "not a number". Python implementation of [NaN](https://en.wikipedia.org/wiki/NaN).
* NULL - this is a SQL keyword. It has no direct representation in Python. 

## ticdat specific issues. 

`ticdat` lets you define a field type as `nullable=True` with `set_data_type`. If this field contains `None`, and `nullable=False`, then a data type failure is reported. Assuming you have `pandas` installed, then a value of `nan` will be flagged as an error for a `nullable=False` field. 

`TicDatFactory` readers consistently create `None` when reading NULL in a database. `PanDatFactory` readers will follow the behavior of `pandas`, which is to create `nan` for PostGres and `None` for SQLite.








