# Origin Story

I wanted to use Python to build Mixed-Integer-Programming engines. At the time (Jan 2014) the only MIP that had a credible Python API was Gurobi, and so I looked to them for guidance. 

The "hello world" code I started with was this diet example [here](https://www.gurobi.com/documentation/5.0/examples/node130.html). (Note this is the Gurobi 5.0 example, roughly circa 2014 - please let me know if the link dies. The current Gurobi examples are a bit of a "trick" to get you to write MIP engines that are hard to port away from Gurobi, I actually encourage you to look to vintage Gurobi for guidance).

From this I learned two things.
* It's convenient to put the data tables into dictionaries.
* It's convenient to put variables and constraints into dictionaries. 

I still think this is a great way to code MIP equations - dictionaries are just very natural to the sort of looping that you want to write when translating a system of equations into code.

My next question was - "Ok, this is cheating, because the data is hard coded into the engine. What's a engine look like that actually reads/writes data from the file system or a database?". This lead me to the "separate model from data" diet examples below.

