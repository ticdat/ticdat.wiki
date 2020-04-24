# Origin Story

I wanted to use Python to build Mixed-Integer-Programming engines. At the time (Jan 2014) the only MIP that had a credible Python API was Gurobi, and so I looked to them for guidance. 

The "hello world" code I started with was this diet example [here](https://www.gurobi.com/documentation/5.0/examples/node130.html). (Note this is the Gurobi 5.0 example, roughly circa 2014 - please let me know if the link dies. The current Gurobi examples are a bit of a "trick" to get you to write MIP engines that are hard to port away from Gurobi, I actually encourage you to look to vintage Gurobi for guidance).

From this I learned two things.
* It's convenient to put the data tables into dictionaries.
* It's convenient to put the variables and constraints into dictionaries. 