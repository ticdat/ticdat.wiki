As with everything in the world of Python, there are some best practices for ticdat that aren't strictly enforced, but are strongly encouraged. Specifically, there are some naming conventions for creating your `TicDatFactory`/`PanDatFactory` objects that will tend to make your code easier to work with. In particular, we strongly encourage you to follow these conventions when deploying on [Enframe](enframe-and-ticdat).

The naming conventions we encourage are best explained by example. We refer you here to the diet.py code.

```
input_schema = TicDatFactory (
    categories = [["Name"],["Min Nutrition", "Max Nutrition"]],
    foods  = [["Name"],["Cost"]],
    nutrition_quantities = [["Food", "Category"], ["Quantity"]])
```

Note that there is a difference in how upper case/lower case and spaces are handled for table names versus field names. The table names are all lower case, and white spaces are represented by underscore. You can see this fully with `nutrition_quantities`. ticdat is smart enough to realize that a user would prefer to see table names that have a mix of upper and lower case, and an actual space instead of underscore. So when the `input_schema` here reads from a directory of csv files, it will recognize that a file named "Nutrition Quantities.csv" is trying to match with the `nutrition_quantities` table. Of course, if the only likely matching table is named "nutrition_quantities.csv", then it will recognize that instead. If both "Nutrition Quantities.csv" and "nutrition_quantities.csv" are present, then it will throw a duplication error and fail to read the data at all. Similar logic is applied the worksheet names when reading from an Excel file. Finally, when deploying on Enframe, the display name of the table will be "Nutrition Quantities", so that the Enframe user has a professional GUI experience.



