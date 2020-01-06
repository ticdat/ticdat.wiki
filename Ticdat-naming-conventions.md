As with everything in the world of Python, there are some best practices for ticdat that aren't strictly enforced, but are strongly encouraged. Specifically, there are some naming conventions for creating your `TicDatFactory`/`PanDatFactory` objects that will tend to make your code easier to work with. In particular, we strongly encourage you to follow these conventions when deploying on [Enframe](enframe-and-ticdat).

The naming conventions we encourage are best explained by example. We refer you here to the diet.py code.

```
input_schema = TicDatFactory (
    categories = [["Name"],["Min Nutrition", "Max Nutrition"]],
    foods  = [["Name"],["Cost"]],
    nutrition_quantities = [["Food", "Category"], ["Quantity"]])
```
Note that there is a difference in how upper case/lower case and spaces are handled for table names versus field names. The table names are all lower case, and white spaces are represented by underscore. Specifically `nutrition_quantities`. 
