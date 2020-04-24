# Origin Story

I wanted to use Python to build Mixed-Integer-Programming engines. At the time (Jan 2014) the only MIP that had a credible Python API was Gurobi, and so I looked to them for guidance. Their original example codes have changed slightly over the years to encourage you to write more Gurobi-specific (and thus less portable) engines, but their current examples are still close enough to the current `ticdat` examples as to illustrate the point.

The "hello world" code I started with was this diet example [here].(https://www.gurobi.com/documentation/9.0/examples/diet_py.html). From this I learned two things.
* It's convenient to put the data tables into dictionaries.
* It's convenient to put the variables and constraints into dictionaries.  (This might be a little less obvious from the current example, but  bear in mind the  `solve` function [here](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/simplest_examples/diet.py) is very similar to the guts of Gurobi's original diet.py example - everything was based on "looping" constructs and dictionaries.)