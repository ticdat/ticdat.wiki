[Origin story](Beginner-ticdat-origin-story) 

# Adding Super Powers

So far, my 2014 self has come to two conclusions.

* Putting data and into dictionaries is very convenient. 
* Separating model from data is important, and thus involves a core `solve` function.

Now, when surveying the Gurobi 5.0 example files I discussed [earlier](Beginner-ticdat-origin-story#the-solve-function), there seemed to be a variety of problems that could be addressed. Many of these in fact were features of AMPL that seemed to be lost when using Python instead.

1. The [diet2.py](https://www.gurobi.com/documentation/5.0/examples/node131.html), [diet3.py](https://www.gurobi.com/documentation/5.0/examples/node132.html), [diet4.py](https://www.gurobi.com/documentation/5.0/examples/node133.html) files looked tedious and error prone to write. It seemed that since there were all involved with creating the same Python data structures from similar external data sources, there ought to be some way to reduce the overhead of creating these files for each engine.
1. These scripts looked like they would give poor error messages (or maybe no error messages at all) if they were pointed at poorly formatted input tables. For example, look at [diet4.py](https://www.gurobi.com/documentation/5.0/examples/node133.html) and tell me what it would to if the "Categories" sheet was organized to have the Max Nutrition column come before the Min Nutrition column? It would just quietly mix up min and max, even though the column headers are right there in the Excel file. This seemed crazy to me. 
