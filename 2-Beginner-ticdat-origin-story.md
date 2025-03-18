[Beginner ticdat](1-Beginner-ticdat-intro)

# Origin Story

I wanted to use Python to build Mixed-Integer-Programming engines. At the time the only MIP that had a credible Python API was Gurobi, and so I looked to them for guidance. 

The "hello world" code I started with was this diet example [here](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/historical_exampless/diet.py). (Note this is a Gurobi 5.0 example. The current diet example has changed a bit to use some newer `gurobipy` features, but the older examples still work and are more relevant to the lessons I'm trying to teach here).

From this I learned two things.
* It's convenient to put the data tables into dictionaries.
* It's convenient to put variables and constraints into dictionaries. 

I still think this is a great way to code MIP equations - dictionaries are just very natural to the sort of looping that you want to write when translating a system of equations into code.

### The solve function

My next question was - "Ok, this is cheating, because the data is hard coded into the engine. What's an engine look like that actually reads/writes data from the file system or a database?". This lead me to the "separate model from data" diet examples below. This is a suite of examples that consist of 4 files. Let me tour them in the sequence that makes the most sense to me, while also suggesting my preferred file names.
* [dietmodel.py](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/historical_exampless/dietmodel.py). Ought to be called `dietsolve.py`  since it defines the `solve` function that can be reused with different data sources. `diet.py` would also be a reasonable name. That said, there is a historical reason why "model" might have been used, which I will explain in a second.
* [diet2.py](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/historical_exampless/diet2.py) Ought to be called `dietdata.py` since all it does is create the input data and launch `dietmodel.solve`. The data here is hard coded into the file.
* [diet3.py](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/historical_exampless/diet3.py) Ought to be called `dietsql.py` since it launches `dietmodel.solve` from data read from a SQLite database.
* [diet4.py](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/historical_exampless/diet4.py) Ought to be called `dietxls.py` since it launches  `dietmodel.solve` from data read from an Excel file.

### Shhhh - here is a secret

I have no explicit confirmation of this, but there is a lot of evidence that this example sequence is copying a lot of ideas, and some terminology, from the [AMPL](https://en.wikipedia.org/wiki/AMPL) math programming language. Nothing wrong with that, copying is natural and fair. (The [OPL](https://en.wikipedia.org/wiki/Optimization_Programming_Language) programming language is a much more explicit copy of AMPL.) AMPL was a great little language that found a passionate following for a reason - it allowed people who weren't formal software engineers to build MIP engines. Nowadays, it makes sense to leave AMPL behind, while retaining as many lessons as we can from what it made it so important in its time.

One of the core design ideas of AMPL is to separate model from data. You first create a single .mod file (short for "model"). This file contains the mathematical logic - essentially the solve function. You then mate the .mod file with a .dat file whose role is to connect to an outside data source, or to hard-code sample data. When running, you launch one of these .mod/.dat pairs.

In the example above `dietmodel.py` is functioning as a .mod file, and the other files are functioning as .dat files. The consistency is too close for me to believe this was completely accidental. That said, I will repeat that I see nothing unfair here, as the primary goal is to create a great example sequence, and not to invent something new for novelties sake.

### Back on point

Getting back to the point of the story, the lesson I learned from  this example (as well as my knowledge of AMPL and OPL) was "People a lot smarter than myself think that separating model from data is crucial, and the best way to do that with Python is to organize your engine around a solve function". 

In fact, "steal from smarter people" is a theme of `ticdat`. A lot of its core ideas can be traced back to the design goals of AMPL and OPL, which were put together by truly distinguished computer scientists. It's no accident that AMPL/OPL both have rich programming features to check for dirty data, just [like ticdat](5-Beginner-ticdat-data-integrity-example).  

This is something to bear in mind when asking yourself "why do I have to learn ticdat?". You're certainly free to achieve these design goals without `import ticdat` in your Python code, but its clearly foolish to eschew the objectives of ticdat.

[Initial Example](3-Beginner-ticdat-initial-example)
