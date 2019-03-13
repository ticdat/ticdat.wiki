This doesn't have anything particular to do with `ticdat`. This is just a convenient public place to store some notes about setting up various MIP python packages on OSX machines.

# setting up gurobipy on OSX

This one was the easiest. Gurobi will provide you with a .pkg file that runs from the command line. (If you're upgrading, please go to the python-packages directory and remove the old `gurobipy` directory). Then go to `/Library` and look for the appropriate Gurobi installed directory. A  `setup.py` file shouldn't be hard to find (my current one is in `/Library/gurobi701/mac64`). From here exectue `python setup.py install`. Then follow the Gurobi instructions on how to create a valid license file.

# setting up docplex to solve locally on OSX

The first step is to download the ILOG CPLEX Optimization Studio 12.5.1 (or whatever is the latest). CPLEX will give you a login and password.

For OSX, you download a .bin file (like `cplex_studio1263.osx.bin`). To get this file installed you need to do a couple things.
* Make sure you have a [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed.
* Give the downloaded file write access (e.g. `chmod 777 cplex_studio1263.osx.bin`)

Then you can install the studio by running the .bin file using `./<bin filename>`, then follow the onscreen prompts.

After the studio is installed you just have to get the `cplex` and `docplex` libraries for python.
* `docplex` is on pypi and easy to install, just run `pip install docplex`.
* `cplex` is trickier, because it's hidden in the CPLEX Studio directory. The installer should have said where the application got installed (for me it was in `~/Applications/`), but then you need to navigate to the this directory: `/<installation directory>/IBM/ILOG/CPLEX_STUDIO1263/cplex/python/2.7/x86-64_osx` (might be slightly different for you). Once you're in this directory run `python setup.py install`

It's just that easy!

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

Feel free to email me with suggestions on how to improve this page. ticdat@opalytics.com