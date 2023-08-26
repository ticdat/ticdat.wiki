## Terminology

* `None` - this is a Python keyword. `None` is only equal to itself. 
* `nan` (aka `float("nan")`) Short for "not a number". Python implementation of [NaN](https://en.wikipedia.org/wiki/NaN).
* NULL - this is a [SQL keyword](https://en.wikipedia.org/wiki/Null_(SQL)). It has no direct representation in Python, and thus you might end up with `None` or `nan` depending on what you are doing. 
    * `pandas` is especially fond of using `nan` instead of `None`. The more generic `pandas.isnull` routine will nicely return `True` for both `nan` and `None`. 

NULL is similar to `nan`  in this important (and sometimes confusing) way. 
* In Python, `float("nan") == float("nan")` (and all its equivalents) will evaluate to `False`. 
  * To make life even more fun, `pandas` has some special code to treat `nan` more like `None` for things like `DataFrame` based joins and duplicate checking.
* In SQL, similarly, NULL data cells will behave as if they are not equal to each other with respect to joins or other field comparison logical checks.

## ticdat specific issues. 

`ticdat` lets you define a field type as `nullable=True` with `set_data_type`. If this field contains `None`, and `nullable=False`, then a data type failure is reported. Assuming you have `pandas` installed, then a value of `nan` will also be flagged as an error for a `nullable=False` field. 

`TicDatFactory` readers consistently create `None` when reading NULL in a database. `PanDatFactory` readers will follow the behavior of `pandas`, which is to create `nan` for PostGres (and also csv) and `None` for SQLite.

In general `ticdat` plays nicely with NULL in the following ways. (At least, most data scientists will probably consider this correct behavior - a real database nerd will likely disagree.)

*  `TicDatFactory`
   * `None` maps onto NULL for reading/writing. 
   * `find_duplicates` can flag duplicate rows in a database if a primary key field is nullable and the NULL is repeated. (With `TicDatFactory`, the `find_duplicates` takes a database connection and not a `dat` object as the argument, but it is a low-SQL implementation that converts to `None` before looking for duplications).
   * `find_foreign_key_failures` will not consider it an error if a child table is connecting to a parent table via `None`. (**Beware**, not true for `nan`).
* `PanDatFactory`
  * `None` or `nan` is `pandas` dependent - for csv and Postgres, `nan` is the typical NULL representation, although there are corner cases where `None` can pop up. Best practice is to just use `isnull`.
  * `find_duplicates` can flag duplicate rows in a `pan_dat` object if a primary key field is nullable and the `nan` is repeated. (This is because of `pandas` treating `nan` in a `None` like manner instead of a NULL like manner)
  *  `find_foreign_key_failures` will not consider it an error if a child table is connecting to a parent table via `nan`. (Again, because of `pandas` treating `nan` more like `None` than NULL).

In general, `nan` used as a flagging value (i.e. with primary or foreign keys) works fine with `PanDatFactory` but it is a bad idea for `TicDatFactory`. This is because `nan` makes for a terrible Python dictionary key entry, and `TicDat` is based on Python dictionaries. (See next section).

## is vs == and what it means for ticdat

* `is` is a Python keyword that indicates whether or not two objects are the same object. It uses the `id` builtin function. 
* `==` is used for an equality check. By default, it will give the same result as `is`, but there many important ways in which `==` evaluates True when `is` evaluates False.
  * The Python containers such as dicts, lists, tuples and sets. Two dictionaries can be different objects (and thus changing one will not change the other) but still evaluate as being `==` if they have matching keys and values. Similar logic applies to sets, tuples  and lists.
  *  Numbers and strings can often be `==` while failing `is`. 
* You're generally making a mistake if you're using `is` with numbers and strings - and for that matter, you probably should try not to use `is` at all. However, `is` needs to be on your radar because of the way Python containers, particularly dictionaries, work, as we will discuss below.

The `is` vs `==` distinction is relevant to `TicDat` objects, which are based on dictionaries. When a dictionary looks up a key, it will match if either `is` or `==` is true. This creates extra confusion with `nan`, since (unlike `None`) there is more than one `nan`. That is `float("nan") is float("nan")` evaluates to `False`. However, the following sequence evaluates to `True`, because the dictionary will have the "same nan" as x.

```
x = float("nan")
d = {x:1}
x in d and (float("nan") not in d)
```

Thus, it's possible for a  Python dictionary (and thus a `TicDat` table) to have more than one `nan` key  and thus appears to violate the rule that keys aren't duplicated.

```
d[float("nan")] = "oops"
len(d) == 2
```

The bottom line - just don't put `nan` in your `TicDat` primary key entries (and also don't use it for foreign key references with `TicDatFactory`). Its fine with `PanDat`/`PanDatFactory` (where `nan` occurs naturally and `pandas` has code to handle it). With `TicDat`/`TicDatFactory`, flagging with `nan` can create troubles, and should be avoided. In general, `nan` won't pop up with `TicDatFactory`... but I am tracking a known bug along these lines with  `PanDatFactory.copy_to_ticdat` [here](https://github.com/ticdat/ticdat/issues/97). Also a Foresta issue popped up from [here](https://github.com/decision-spot/roundoff_helper/issues/85).













