The `add_data_row_predicate` and `find_data_row_failures` functions  have advanced functionality that is difficult to fully explain in a docstring, hence the need for this supporting wiki page.

### Example 1

```
def make_kwargs_for_min_max_check(dat):
    full_parameters = input_schema.create_full_parameters_dict(dat)
    return {"min_adjuster": full_parameters["Minimum Nutrition Adjustment Factor"]}
def min_max_predicate(row, min_adjuster):
    # this function is different from the default predicate - it returns True for success and the error message
    # for failure
    if row["Max Nutrition"] >= row["Min Nutrition"] * min_adjuster:
        return True
    return f"Min Nutrtion of {row['Min Nutrition'] * min_adjuster} is bigger than {row['Max Nutrition']}"
input_schema.add_data_row_predicate(
    "categories", predicate_name="Min Max Check",
    predicate=min_max_predicate,
    predicate_kwargs_maker = make_kwargs_for_min_max_check,
    predicate_failure_response = "Error Message" # indicating that this is a non-typical predicate
)
```

The function `make_kwargs_for_min_max_check` will be called exactly once per call to `input_schema.find_data_row_failures`.  The dict returned by `make_kwargs_for_min_max_check` is in turn unpacked for each call to  `min_max_predicate` (which is done once for each row of the categories table).

This example also demonstrates how `predicate_failure_response = "Error Message"` works.  The `min_max_predicate` function returns `True` (the one and only Python `True`) if the row is clean and an error message string if its dirty.  The row specific error message string is then returned by future calls to `find_data_row_failures` (and of course woven into Roundoff's GUI).
### Example two
```
def make_kwargs_for_advanced_integrity_checks(dat):
    # code here that builds an elaborate data structure in the pre_processed_dat object 
    # lets assume this function is somewhat time consuming
    return {"pre_processed_dat": pre_processed_dat}
def table_one_check_with_advanced_integrity(dat, pre_processed_dat):
    # code here to set the rtn boolean
    return rtn
def table_two_check_with_advanced_integrity(dat, pre_processed_dat):
    # code here to set the rtn boolean
    return rtn
input_schema.add_data_row_predicate(
    "table_one", predicate_name="Table One Check",
    predicate=table_one_check_with_advanced_integrity,
    predicate_kwargs_maker = make_kwargs_for_advanced_integrity_checks
)
input_schema.add_data_row_predicate(
    "table_two", predicate_name="Table Two Check",
    predicate=table_two_check_with_advanced_integrity,
    predicate_kwargs_maker = make_kwargs_for_advanced_integrity_checks
)
```
Here we demonstrate how a single pre-processing function (`make_kwargs_for_advanced_integrity_checks`) can be reused by different row predicates without being called more than once. When `input_schema.find_data_row_failures` is called, the result of calling `make_kwargs_for_advanced_integrity_checks(dat)` just one time will be  used for both the `table_one` and `table_two` checks.