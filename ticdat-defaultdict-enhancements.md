# TicDat DefaultDict And Assignment Enhancements

`TicDat` objects (i.e. objects created by `TicDatFactory`) have enhancements that make writing to them more easy than using a pure dictionary representation of a table. For example, lets make a simple one two table schema.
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

For example, if I do this

```
dat.table_one['a'] = [5, 10]
```

Then it does the exact same thing as this.

```
dat.table_one['a'] = {'Field Two': 5, 'Field Three': 10}
```


