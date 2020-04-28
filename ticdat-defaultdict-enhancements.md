# TicDat defaultdict and Assignment Enhancements

`TicDat` objects (i.e. objects created by `TicDatFactory`) have enhancements that make table population easier than with a pure dictionary representation of a table. For example, lets make a simple two table schema.
```
schema = TicDatFactory(table_one=[['Field One'], ['Field Two', 'Field Three']], 
                       table_two=[['Other Field One'], ['Other Field Two']])
schema.set_default_value('table_two', 'Other Field Two', 100)
```
 (As an aside, just to make things more clear, I'm not reusing the same field name in the two different tables, but of course I could if I wanted to. I.e. `table_two=[['Field One'], ['Field Two']]` would work as expected).

Now let's make a data object.

```
dat = schema.TicDat()
```

Ok, now you probably realize that both `dat.table_one` and `dat.table_two` are empty dictionaries. That said, I can do things to populate these two dictionaries that would flummox a general purpose `dict`.

### Assignment enhancements 

`ticdat` can intercept the `=` assignment (in certain situations) to make data table population more easy.

For example, if I do this

```
dat.table_one['a'] = [5, 10]
```

Then it does the exact same thing as this.

```
dat.table_one['a'] = {'Field Two': 5, 'Field Three': 10}
```

Remember, `dat.table_one` isn't just a dictionary - its a "dict-of-dicts". So no matter what you do, `dat.table_one['a']` will always be a dictionary (the data row dictionary). At the end of the day, `dat.table_one['a']['Field Two']` is supposed to be a value, so `dat.table_one['a']` has to be a dictionary.

So `ticdat` is smart enough to intercept an assignment to the inner dictionary (the data row dictionary) and turn the list `[5, 10]` into the dictionary ` {'Field Two': 5, 'Field Three': 10}`, using the field sequencing you provided when you created the schema. 

Something similar can happen with table_two, which only has one data field. So here, if I do

```
dat.table_two['b'] = 100
```

It will do the same thing as 

```
dat.table_two['b'] = {'Other Field Two': 100}
```
Here, `ticdat` is intercepting the assignment to the data row dictionary, and since this dictionary is supposed to have one entry anyway, it knows what to do with the number 100.  Again, because of how you defined the schema, then `dat.table_two['b']` must be a dictionary with one key (the field name `'Other Field Two'`) and one value (whatever value `'Other Field Two'` takes on for this row). So its not risky to intercept the assignment here and see that the number 100 is intended to populate the single data field.

At this point, you probably have guessed that  `dat.table_two['b'] = [100]` also works. All three assignment options result in 

```
dat.table_two['b']["Other Field Two"] == 100
```
evaluating to `True`.

### Default values

First, lets remember that `ticdat` uses a default-default of 0 for data fields. So the schema defined above has a default value of 100 for "Other Field Two" and 0 for "Field Two" and "Field Three". `ticdat` can use these to populate the data table dictionaries as if they were similar the `collections.defaultdict` that comes with Python. 

For example, what happens when we do this?

```
dat = schema.TicDat()
dat.table_one['c']['Field Two'] = 12
```

Its  a little more complicated then it looks. Since `table_one` is initialized to be empty, then there is no data row to be referenced with `dat.table_one['c']` (because `c` is not one of the keys of the initially empty dictionary that is `dat.table_one`). So, in default dictionary style, it creates that row, initializes it with the default values, and then performs the assignment. In other words, there is an "missing line" that `ticdat` implements for you, so that you result is the same as if you did this

```
dat = schema.TicDat()
dat.table_one['c'] = {'Field Two': 0, 'Field Three': 0} # missing line that ticdat infers you need 
dat.table_one['c']['Field Two'] = 12
```

Something similar can happen when we do this

```
dat = schema.TicDat()
dat.table_two['d']['Other Field Two'] += 100
```

This is the equivalent of this

```
dat = schema.TicDat()
dat.table_two['d'] = {'Other Field Two': 0}
dat.table_two['d']['Other Field Two'] += 100
```

But bear in mind, there is nothing "special" about the single data field table with respect to the use of default values to implement default dict functionality. For example, 

```
dat = schema.TicDat()
dat.table_two['d'] += 100
```

does **NOT** work, although I admit it would be handy if it did. There is probably some way I can make it work, but it hasn't yet been important to me to try.