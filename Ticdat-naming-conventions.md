As with everything in the world of Python, there are some best practices for ticdat that aren't strictly enforced, but are strongly encouraged. Specifically, there are naming conventions for creating your `TicDatFactory`/`PanDatFactory` objects that will tend to make your code easier to work with. In particular, we strongly encourage you to follow these conventions when deploying on an app deployment platform like [Enframe](enframe-and-ticdat) and Roundoff.

The naming conventions we encourage are best explained by example. We refer you here to the diet.py code.

```
input_schema = TicDatFactory (
    categories = [["Name"],["Min Nutrition", "Max Nutrition"]],
    foods  = [["Name"],["Cost"]],
    nutrition_quantities = [["Food", "Category"], ["Quantity"]])
```

Note that there is a difference in how upper case/lower case and spaces are handled for table names versus field names. The table names are all lower case, and white spaces are represented by underscore. You can see this fully with `nutrition_quantities`. ticdat is smart enough to realize that a user would prefer to see table names that have a mix of upper and lower case, and an actual space instead of underscore. So when the `input_schema` here reads from a directory of csv files, it will recognize that a file named "Nutrition Quantities.csv" is trying to match with the `nutrition_quantities` table. Of course, if the only likely matching table is named "nutrition_quantities.csv", then it will recognize that instead. If both "Nutrition Quantities.csv" and "nutrition_quantities.csv" are present, then it will throw a duplication error and fail to read the data at all. Similar logic is applied to the worksheet names when reading from an Excel file. Finally, when deploying on Enframe, the display name of the table will be "Nutrition Quantities", so that the Enframe user has a professional GUI experience.

However, the field names in our example are all professional looking strings. There is an appropriate usage of both upper and lower case, and the words are separated by a space character and not an underscore. For example, the two data fields `"Min Nutrition", "Max Nutrition"`. These are the same column names you should use in your .csv or Excel data files, and they are the column names that will be created when deploying on Enframe.

The reason for this difference is that the tables become attributes of the `TicDat`/`PanDat` objects, and thus ought to obey general Python [naming conventions](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html). The field names, however, are simply strings that are passed to indexing functions via hard braces. Hence, a piece of code like this `dat.nutrition_quantities[f,c]["Quantity"]` reads as follows. "`dat` is a `TicDat` object from which we look up the associated `nutrition_quantities` table. We then find the data row whose two primary key fields match the `(f, c)` tuple. We then find the value for the "Quantity" field of that row". Or, similarly with a `PanDat` object, the code `dat.players["Average Draft Position"]` reads as follows. "`dat` is a `PanDat` object from which we look up the `players` table as `DataFrame`. We then find the `Series` in that `DataFrame` that matches with the "Average Draft Position" column".

To summarize, when defining your `TicDatFactory`/`PanDatFactory` objects please obey the following naming conventions.
* Use all lower case for table names, and replace white space with underscore. ticdat will do extra work to insure that users can be presented with more professional looking names.
* Use upper/lower case and white space appropriately when defining field names. ticdat will generally look for these exact names when interacting with outside data sources.

Finally, note that when deploying on Roundoff or [Enframe](enframe-and-ticdat) there are overrides that a developer can define to control the table display names with more precision, although such fine grain control should be used carefully.


