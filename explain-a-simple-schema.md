The way schemas are created in `ticdat` is important enough to merit its own deep dive. Lets look at this

```
input_schema = TicDatFactory (
    categories = [["Name"],["Min Nutrition", "Max Nutrition"]],
    foods  = [["Name"],["Cost"]],
    nutrition_quantities = [["Food", "Category"], ["Quantity"]])
```

What's going on here? We're defining a schema with three tables, and 8 fields spread across those three tables. Here are a few things that might confuse you.
* Cosmetically, we define the table names differently than field names. We use camel_case (i.e. all lower case, with underscores instead of spaces) for the former and not the latter. The reasons why we do this are explained [here](Ticdat-naming-conventions).
* The field names are organized into two sub-lists.
  * The first sub list defines the primary key fields. 
  * The second sub list defines the data fields.


