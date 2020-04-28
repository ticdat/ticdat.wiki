The way schemas are created in `ticdat` is important enough to merit its own deep dive. Consider this example.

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

### Organizing The Dictionaries 

So, for example, the categories table has two data fields and one primary key field. If I navigate to [this](https://github.com/ticdat/ticdat/tree/master/examples/beginner_ticdat/command_line_example) example and do the following.

```
import diet
dat = diet.input_schema.json.create_tic_dat("diet.json")
```

Then I can look up an entry in the `dat.foods` like this.
```
 dat.foods["fries"]
```
 
If you run this in a notebook, the result looks like this.
```
_td:{'Cost': 1.89}
```

This is `ticdat` telling you that `dat.foods["fries"]` is itself a dictionary (a special kind of dictionary, but just a dictionary) with key "Cost" and value 1.89.  Similarly, we can compute the following evaluations.
```
>>> dat.nutrition_quantities["ice cream", "fat"]
_td:{'Quantity': 10}
>>> dat.categories["protein"]
_td:{'Min Nutrition': 91, 'Max Nutrition': 300}
```

So because foods has a single primary key field, its dictionary is indexed by a single entry. The same is true with categories. Because the nutrition quantities table has two primary key fields, its dictionary is indexed by 2 element tuples. A bit of Python magic that has nothing to do with `ticdat` insures that `dat.nutrition_quantities["ice cream", "fat"]` evaluates the same as `dat.nutrition_quantities[("ice cream", "fat")]` but it amounts to the same thing - every key in the nutrition quantities dictionary is a tuple with two entries.

#### Duplicated Rows.

We have now seen how the primary key fields organize what type of dictionaries are created. One aspect of  dictionaries is that each key be unique. Thus, once an `input_schema.TicDat` object has been created, there is only one possible evaluation for `dat.foods["fries"]`. This is why there is no `TicDatFactory.find_duplicates` function. You cannot check for duplicated rows after the data has been loaded into a `TicDat` object. You can, however, look for duplicates before reading in the data, using routines like `TicDatFactory.csv.find_duplicates` or `TicDatFactory.xls.find_duplicates`. 

A `PanDatFactory` works a little differently with row duplication, since the attributes of a `PanDat` object are `pandas.DataFrame` objects, and not dictionaries. As a result, there is a `PanDatFactory.find_duplicates` subroutine, but there are no subroutines like `PanDatFactory.csv.find_duplicates`.

For a deeper dive into duplicated rows specifically, and dirty data in general, please see the notebooks [here](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/diet/ticdat_and_dirty_data.ipynb) and [here](https://github.com/ticdat/ticdat/blob/master/examples/amplpy/diet/ticdat_and_dirty_data.ipynb).
