# Origin Story

I wanted to use Python to build Mixed-Integer-Programming engines. At the time (Jan 2014) the only MIP that had a credible Python API was Gurobi, and so I looked to them for guidance. 

The "hello world" code I started with was this diet example [here](https://www.gurobi.com/documentation/5.0/examples/node130.html). (Note this is the Gurobi 5.0 example, roughly circa 2014 - please let me know if the link dies).

From this I learned two things.
* It's convenient to put the data tables into dictionaries.
* It's convenient to put the variables and constraints into dictionaries.  (This might be a little less obvious from the current example, but  bear in mind the  `solve` function [here](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/simplest_examples/diet.py) is very similar to the guts of Gurobi's original diet.py example - everything was based on "looping" constructs and dictionaries.)