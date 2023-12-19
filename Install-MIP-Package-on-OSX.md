This doesn't have anything particular to do with `ticdat`. This is just a convenient public place to store some notes about setting up various MIP python packages on OSX machines.

# setting up gurobipy on OSX

Just `pip install gurobipy` and then get your license set up from the [Gurobi](https://www.gurobi.com/) web page. (Or skip licensing... the non-licensed Gurobi allows 2K X 2K) files.)

Feel free to look in the history of this wiki page to see how things were before `gurobipy` was on PyPi. It was never hard, in my experience,. 


# setting up docplex to solve locally on OSX

Step 1 here is `pip install docplex`.

Step 2, if you have an Intel chip (i.e. an old Mac) then you can just `pip install cplex`.  Then you have the community license.

For a modern Mac with Apple Silicon (i.e. M1 or M2 chips) then you won't be able to `pip install cplex` directly. AFAIK, this is because IBM doesn't offer a .whl file that works with Apple Silicon architecture. See "We support only intel chip on Mac, not the M1 arm64 chip." from [here](https://github.com/google/or-tools/issues/3499). Also, the file options provided [here](https://pypi.org/project/cplex/#files), which looks like they have `cplex` whl files for Intel but not M1/2 chips.  Also worthwhile info [here](https://discuss.python.org/t/apple-silicon-and-packaging/4516)

That said, there is a solution here based on Rosetta. This was all passed on to me by [Sean Kelley](https://github.com/spkelle2), who did some high quality detective work on this topic.  Run the following from the Terminal window to create and activate a `conda` environment that uses Rosetta to run x86 packages.

```
CONDA_SUBDIR=osx-64 conda create -n cplex -c ibmdecisionoptimization cplex docplex
conda activate cplex
```

I still had trouble with this, as `pip` wasn't working for me in the `cplex` environment created by the above commands, but it did at least let me get basic tests to pass. I personally think its awkward that IBM forces you to use rosetta this way ... perhaps if enough people complain then they will release an Apple Silicon .whl file for us. 

# setting up xpress to solve on OSX

This used to be much harder (see history). Its great that FICO has improved this to make things easy. You can just `pip install xpress` if you want the community license.

With the "xpauth.xpr" file... I set the XPAUTH_PATH environment variable to be the full path to this file. (A .profile or .zshrc file with an 
`export XPAUTH_PATH="/here/it/is/xpauth.xpr"` 
line is the natural way to do this).

They have very helpful documentation like [this](https://www.fico.com/fico-xpress-optimization/docs/latest/installguide/dhtml/chapinst1.html?scroll=seccommlic]).


# the pulp cplex combo on OSX

I was using [this](https://coin-or.github.io/pulp/guides/how_to_configure_solvers.html) page as my guide. Bear in mind, on an OSX machine, the file is just called `cplex` not `cplex.exe`. I found it by executing `printenv` and then poking around the directory indicated by the `CPLEX_STUDIO_DIR1210` environment variable. I found it in the directory resulting from appending `cplex/bin/x86-64_osx/` to the `CPLEX_STUDIO_DIR1210`  directory. This same directory was then added to the `PATH` environment variable by editing the `.profile` (or `.zshrc`) file. In other words, fairly normal MacOSX sys admin stuff.

# Misc MIP notes

This section isn't even about installations. Its just some notes on MIP APIs that I think are helpful. 

[SOS constraint](https://www.gurobi.com/documentation/current/refman/py_sos.html#:~:text=A%20type%201%20SOS%20constraint,contiguous%20in%20the%20ordered%20set.)

[Indicator constraint](https://www.ibm.com/support/pages/difference-between-using-indicator-constraints-and-big-m-formulation) (Gurobi and FICO both have these as well, I thought this was a nice page explaining "Big M vs indicator" from CPLEX. 
 

# Some old notes

Here are my older instructions for installing CPLEX which worked on my intel powered mac in 2020.

------

* The first step is to navigate the IBM support until you can get the download for the latest version of CPLEX. This was a file called `IBM_DownloadDirector.jnlp`, which would execute to create a directory called `DownloadDirector` by default. 
* Inside of `DownloadDirector` was a file named `cplex_studio1210.osx.zip`. This in turn unpacked to create `cplex_studio12100-osx.app`, which could be opened from the command line like a normal OSX app.
* This app guided through an install process that included some specific python instructions. 
* Once the install process was complete, you just needed to execute the `python setup.py install` statement that was specified by the install app. Specifically, with the `setup.py` file in `/Applications/CPLEX_Studio1210/python`.