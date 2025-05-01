I use the term "automunging" to refer to adjusting the data in the `dat` object (either `TicDat` or `PanDat`) returned from one of the `create_tic_dat` or `create_pan_dat` subroutines.  The `TicDat`/`PanDat` initializers **never** munge any of the data passed to them, but subroutines like `input_schema.xlsx.create_pan_dat` will, under certain conditions, munge data cells to be something other than the most natural return value.  This is  what I'm calling "automunging". 

For the most part, `ticdat` doesn't munge the data that it reads from external data sources. When reading from csv, json, Excel or Postgres, `ticdat` tries to accurately reflect the stored data. If that means reading in a data cell that will raise a data integrity error later on, so be it. The thinking is, "[explicit is better than implicit](https://peps.python.org/pep-0020/#the-zen-of-python)", and thus its better for the end user to discover that the data source has data integrity problems, than for those problems to be disguised by the automated munging of data. 

Prior to the 0.2.28 release, automunging did occur in the following ways.

* The parameters table would try to adjust text to `datetime`, or text to number, but only for data rows that corresponded to parameters for which that adjustment was appropriate.
* For the rest of the tables, if `datetime=True` was true for the data type of a given field, then automunging would attempt to create a `TimeStamp`/`datetime` object from a string. 

In both cases, if no such munging was possible (i.e. if setting `x = float(x)` would throw an exception) then the original data was left unadulterated.

**Multi type field automunging**

Starting with the 0.2.28 release, `ticdat` will automunge fields for which the relevant call to `set_data_type`   had `number_allowed` as `True`, `datetime` as `False`, and `strings_allowed` as a non-empty collection or `'*'`. In other words, a column that wasn't already automunging for `datetime`, and that accepts both numbers and text, will now automunge text to numbers. As you might expect, text that cannot be converted to float will be left as-is.

In other words, a multitype column will now automunge in a manner very similar to a multitype parameter.

Since this is new behavior, we want to be nice to programmers who don't want anything to change when they upgrade their `ticdat` package. To disable this new automunging, use the `set_automunge_multitype_fields` function of the `TicDatFactory`/`PanDatFactory`. 

## invoking the automunging programmatically 

The easiest way to invoke the automunging from a subroutine is to buffer through a JSON string. For example, 

```
dat2 = tdf.json.create_tic_dat(tdf.json.write_file(dat, ""))
```

Will create a copy of `dat` that has been processed by whatever automunging is appropriate for `tdf`. This works if `tdf` is a `TicDatFactory` or `PanDatFactory`. 