[Origin story](2-Beginner-ticdat-origin-story) 

# Initial Example

So far, my 2014 self has come to two conclusions.

* Putting data into dictionaries is very convenient. 
* Separating model from data is important, and this requires a core `solve` function.

Now, when surveying the Gurobi 5.0 example files I discussed [earlier](2-Beginner-ticdat-origin-story#the-solve-function), there seemed to be a variety of problems that could be addressed with a dedicated library. Many of these in fact were features of AMPL/OPL that seemed to be lost when transitioning to Python.

1. The [diet2.py](https://www.gurobi.com/documentation/5.0/examples/node131.html), [diet3.py](https://www.gurobi.com/documentation/5.0/examples/node132.html), [diet4.py](https://www.gurobi.com/documentation/5.0/examples/node133.html) files (what I will call the satellite files) looked tedious and error prone to write. It seemed to me that since they were all involved with creating the same Python data structures from similar external data sources, there ought to be some way to reduce the overhead of creating these files for each engine.
1. These scripts looked like they would give poor error messages (or maybe no error messages at all) if they were pointed at poorly formatted input tables. For example, look at [diet4.py](https://www.gurobi.com/documentation/5.0/examples/node133.html) and ask what it would do if the "Categories" sheet was organized to have the Max Nutrition column come before the Min Nutrition column? It would just quietly mix up min and max, even though the column headers are right there in the Excel file. This seemed crazy to me.
1. The `solve` in [dietmodel.py](https://www.gurobi.com/documentation/5.0/examples/node134.html) is going to need one honking big docstring to make it professional. What data type is `categories` supposed to be? What about `minNutrition`?  `maxNutrition`? You're going to need  to write 1-2 lines for each of those 6 arguments, and probably a few more to explain how they all relate to each other. Thats 10-15 lines of comments that need to be carefully thought out, all to describe a common collection of data structures that also need to be thought through for each of the 3  satellite .py files. And, of course, the same requirements exist for the solution data returned by `solve`. (The Gurobi examples are cheating a bit by simply printing out the solution as text, as opposed to saving it to the file system.)

### Eureka!

This seemed like an important insight. _Its the same sort of logic in all 4 places!!!_. Each of the three data  satellites, and the doc string of the `solve`, all revolve around the same questions - "What are the table names, what are the field names, and how do I organize the tables into dictionaries?". These questions needs to be addressed, in code and in documentation, for both the input and output tables. What if we use some common method of defining tables and fields, and reading/writing them from the file system, to minimize this overhead?

With this in mind, I created the initial  the initial `ticdat` diet example, reproduced [here](https://github.com/ticdat/ticdat/tree/master/examples/beginner_ticdat/initial_example).
* [diet.py](https://github.com/ticdat/ticdat/blob/master/examples/beginner_ticdat/initial_example/diet.py) - This is the `ticdat` version of [dietmodel.py](https://www.gurobi.com/documentation/5.0/examples/node134.html). As expected, it implements the core `solve` function. In lieu of docstrings (which would be short and sweet if provided) it also defines `input_schema` and `solution_schema`. The two objects respectively define the input requirements and return format of the `solve` function. I deep dive further into how a schemas work [here](explain-a-simple-schema).
* [dietdata.py](https://github.com/ticdat/ticdat/blob/master/examples/beginner_ticdat/initial_example/dietdata.py) - The `ticdat` version [diet2.py](https://www.gurobi.com/documentation/5.0/examples/node131.html).  Launches the `solve` function from a small, hard coded data set.
* [dietsql.py](https://github.com/ticdat/ticdat/blob/master/examples/beginner_ticdat/initial_example/dietsql.py) - The `ticdat` version of [diet3.py](https://www.gurobi.com/documentation/5.0/examples/node132.html). Reads from a SQLite database file "diet.db" that is expected to be in the working directory, and if the solve works, writes the results back to a "solution.db" SQLite database file.
* [dietxls.py](https://github.com/ticdat/ticdat/blob/master/examples/beginner_ticdat/initial_example/dietxls.py) - The `ticdat` version of [diet4.py](https://www.gurobi.com/documentation/5.0/examples/node133.html). Reads from an Excel file "diet.xls" that is expected to be in the working directory, and if the solve works, writes the results back to a "solution.xls" Excel file.  

### Its the same, except now its much better

The following advantages of using `ticdat` are now apparent.
* The `solve` function is almost completely self-documenting. It requires the `dat` object to have been created by `input_schema`, and, if successful, it will return an object created by `solution_schema`.
* The satellite files are reduced to almost nothing. They are **much** shorter than their Gurobi counterparts. This reduction is even more pronounced when you realize the Gurobi examples aren't bothering to write the solution back to the filesystem. In fact, the `ticdat` satellite files are so short that one wonders if there is some way to simply avoid them altogether.
* The satellite files are far more robust. For example, the columns are actually read from the Excel file, so you don't have to assume column ordering. If you play around with this example, you will find good error messages (or diagnostic warnings) for missing table and field names in both the SQLite database file and Excel file.

[Command Line Example](4-Beginner-ticdat-command-line-example) 
