`ticdat` is most easily understood as "an easy-to-learn [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) for building data science apps".  Alternately, a "shim library to provide ORM functionality for `pandas`". 
 
We have built our example library following the pattern of "`PanDatFactory` for connecting `pandas` to AMPL" and "`TicDatFactory` for serving dict-of-dict tables to `gurobipy`".  That said, there is no reason one couldn't use Python packages like [Pyomo](http://www.pyomo.org/), [PuLP](http://pythonhosted.org/PuLP/), `docplex` or `xpress` in lieu of `gurobipy`. Indeed, `ticdat` provides a `Model` class for writing math code that can easily switch between `gurobipy`, `docplex` or `xpress`.

For developers who prefer other modeling languages to AMPL, we do provide some convenience routines for OPL and Lingo. However, it is important to note that AMPL has built the `amplpy` package precisely to facilitate the `pandas.DataFrame` connectivity that `PanDatFactory` provides. As of this writing, an analogous package doesn't exist for any of the other modeling languages. For this reason, we strongly recommend AMPL for developers who prefer the "runnable LaTeX" feel that a modeling language provides.

### Input data integrity checking with ticdat and AMPL

The design goals of `ticdat` were inspired by AMPL’s pattern of cleanly separating model from data, as well as its ability to thoroughly validate input data prior to solving. As a result, the [AMPL examples](https://github.com/ticdat/ticdat/tree/master/examples/amplpy) all demonstrate data integrity checking that is technically redundant. That is to say, the AMPL model should never encounter a data integrity failure, because the `ticdat` code is comprehensively checking for problems in the input data.  

That said, we encourage developers to validate their data both with `ticdat` and AMPL code, just as we demonstrate. There are a couple of reasons to prefer this approach.

* Your engine might be passed off to an integration engineer that has little to no familiarity with AMPL, but is quite familiar with Python and `pandas`. In such a case, the `ticdat` code will function as "runnable documentation" for your engine's data requirements.
* The mathematical core of your engine might be developed by (or in collaboration with) a domain expert with little to no familiarity with Python.  In such a case, embedding data integrity validation in the AMPL model fulfills the same "runnable documentation" purpose.
* There is little penalty in implementing the data integrity checking with both AMPL and `ticdat` code. Both tools facilitate such checking in a concise manner. 