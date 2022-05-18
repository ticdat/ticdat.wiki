* `clone_` functions added to `TicDatFactory` and `PanDatFactory` to support the following schema manipulations via cloning.
  * Adding a table. (Removing a table has been available for a while with the `table_restrictions` argument of the vanilla `clone`.
  * Adding a column.
  * Removing a column.
  * Renaming a column. 
* `duplicates_ticdat_init` flag available to better manage the duplicate rows when initializing `TicDat` objects. (#151)
* munging speed improvement for infinity io flag (#131)
* `-r` command line support for Roundoff. #159
* Enframe support removed. 
  * `-e` command line argument now used for something else.
  * `dat_restricted` `sln_restricted` removed from `ticdat`. (These are super-easy to re-create manually is anyone needs them for backwards compatibility).
* Fixed empty-string bug when checking a `datetime` data type. (#162)
* `tooltips` added to `TicDatFactory`, `PanDatFactory` for better schema documentation. (#156)
* `-e` command line argument now supports creation of data integrity errors report. (#164).
* `TicDatFactory` and `PanDatFactory` now consistent in terms of always json-dumping an empty list for an empty table.
* `get_row_predicates` added to `TicDatFactory`, `PanDatFactory` to allow easier programmatic assessment of current row predicates.
* `remove_parameter` added to `TicDatFactory`, `PanDatFactory`.
* `TicDatFactory` now allows default values for primary key fields.


