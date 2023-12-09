This doesn't have anything particular to do with `ticdat`. This is just a convenient public place to store some notes about setting up various MIP python packages on OSX machines.

# setting up gurobipy on OSX

Just `pip install gurobipy` and then get your license set up from the [Gurobi](https://www.gurobi.com/) web page. (Or skip licensing... the non-licensed Gurobi allows 2K X 2K) files.)

Feel free to look in the history of this wiki page to see how things were before `gurobipy` was on PyPi. It was never hard, in my experience,. 


# setting up docplex to solve locally on OSX

* The first step is to navigate the IBM support until you can get the download for the latest version of CPLEX. This was a file called `IBM_DownloadDirector.jnlp`, which would execute to create a directory called `DownloadDirector` by default. 
* Inside of `DownloadDirector` was a file named `cplex_studio1210.osx.zip`. This in turn unpacked to create `cplex_studio12100-osx.app`, which could be opened from the command line like a normal OSX app.
* This app guided through an install process that included some specific python instructions. 
* Once the install process was complete, you just needed to execute the `python setup.py install` statement that was specified by the install app. Specifically, with the `setup.py` file in `/Applications/CPLEX_Studio1210/python`.

This process was much improved from the CPLEX 12.5 experience I had a few years ago (look in the history of this wiki page to see the previous steps I had to go through) so someone clearly put some effort into making this more professional.

# setting up xpress to solve on OSX

 * Don't forget you need to be in Python 3.X
 * You will be provided with a <foo>.tar file that needed to be unpacked.
   * Here `foo`=xp8.0.4_macos_x86_64_setup.tar
 * This created a `foo` directory. In that directory there was a install.sh. Run it with `sudo sh install.sh` and it does intallish stuff and creates and populates `/opt/xpressmp/`.
 * `/opt/xpressmp/` needs to be part of the python path. I edited my custom .pth file appropriate to python 3.X to include `/opt/xpressmp/`, but you might use system variables instead.
 * Now open ipython and execute `import xpress`. This probably gives the "ImportError: dlopen...Library not loaded: libxprs.dylib ... Reason: image not found" error.
 * Fix this with `export DYLD_LIBRARY_PATH=/opt/xpressmp/lib/` from command shell. 
   * I just redo this step every time I test `ticdat` against xpress, but obviously there is some way to automate this step.
 * Again try `import xpress`. If there is a licensing error, make sure to get the appropriate .xpr licensing file and place it in the directory you're running from. 


# the pulp cplex combo on OSX

I was using [this](https://coin-or.github.io/pulp/guides/how_to_configure_solvers.html) page as my guide. Bear in mind, on an OSX machine, the file is just called `cplex` not `cplex.exe`. I found it by executing `printenv` and then poking around the directory indicated by the `CPLEX_STUDIO_DIR1210` environment variable. I found it in the directory resulting from appending `cplex/bin/x86-64_osx/` to the `CPLEX_STUDIO_DIR1210`  directory. This same directory was then added to the `PATH` environment variable by editing the `.profile` file. In other words, fairly normal MacOSX sys admin stuff.

# Misc MIP notes

This section isn't even about installations. Its just some notes on MIP APIs that I think are helpful. 

[SOS constraint](https://www.gurobi.com/documentation/current/refman/py_sos.html#:~:text=A%20type%201%20SOS%20constraint,contiguous%20in%20the%20ordered%20set.)

[Indicator constraint](https://www.ibm.com/support/pages/difference-between-using-indicator-constraints-and-big-m-formulation) (Gurobi and FICO both have these as well, I thought this was a nice page explaining "Big M vs indicator" from CPLEX. 
 