The `add_data_row_predicate` and `find_data_row_failures` functions  have advanced functionality that is difficult to properly describe in a docstring, hence the need for this supporting wiki page.

Consider the following example
```
```
def make_kwargs_for_min_max_check(dat):
    full_parameters = input_schema.create_full_parameters_dict(dat)
    return {"min_adjuster": full_parameters["Minimum Nutrition Adjustment Factor"]}
def min_max_predicate(row, min_adjuster):
    # this function is different from the default predicate - it returns True for success and the error message
    # failure
    if row["Max Nutrition"] >= row["Min Nutrition"] * min_adjuster:
        return True
    return f"Min Nutrtion of {row['Min Nutrition'] * min_adjuster} is bigger than {row['Max Nutrition']}"
input_schema.add_data_row_predicate(
    "categories", predicate_name="Min Max Check",
    predicate=lambda row, min_adjuster: row["Max Nutrition"] >=
                                        row["Min Nutrition"] * min_adjuster,
    predicate_kwargs_maker = make_kwargs_for_min_max_check,
    predicate_failure_response = "Error Message" # indicating that this is a non-typical predicate
)
```

The function `make_kwargs_for_min_max_check` will be called exactly once per call to `input_schema.find_data_row_failures` to create the `kwargs` dict this is in turn unpacked when `predicate` is called.
