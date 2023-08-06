Add notes here  to prep for the 0.2.23 release

- PanDatFactory.xls.write_file creates "We found a problem with some content" #179
- example code has minor improvements
- fixed minor bug in write_schema for PG so that default values are written to PG even when include_ancillary_info is False.
- changed write_schema so that a datetime data typed column with a string default and a text PG column type will retain the default.
- write_data accepts table specific context manager (Foresta uses [here](https://github.com/decision-spot/roundoff_helper/issues/10))

Will fix these in this release

- clone_add_a_column has a bad argument check #184
- faster_df_apply cleaned up a bit for newer pandas #182
- TypeError: '<' not supported between instances of 'str' and 'int' #173





