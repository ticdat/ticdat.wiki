# Status

_Remember for future releases_ .. review [here](https://github.com/ticdat/ticdat/issues/144)

`ticdat` 0.2.23 is currently available on [PyPi](https://pypi.python.org/pypi/ticdat/). 

`ticdat` supports Python 3.* only. 

On-line documentation is [here](https://ticdat.github.io/ticdat/).

# Installation instructions

```
pip install ticdat
```

# Beta releases

Sometimes it makes sense to share a share a newer version of ticdat than what is available on pypi. Because ticdat is pure Python it is easy to install it directly from Github itself. 

So to install a specific tagged version of ticdat (which might be an older version of ticdat, or might be a newer version than what is on pypi) use a `git+https` command. For example, to install the most current internal version....

```
pip install git+https://github.com/ticdat/ticdat.git@0.2.22.2
```

Or for an older internal version.

```
pip install git+https://github.com/ticdat/ticdat.git@0.2.19.6
```

Or if you're more brave and know the commit SHA you want

```
pip install git+https://github.com/ticdat/ticdat.git@97162289a9ca2d9fb251249eaa6b3bedea2a8912
```


## Additional packages

`ticdat` works almost exclusively with the [Python Standard Library](https://docs.python.org/3/library/). It specifies no auto-installed dependencies.

The following packages are optionally recognized.
 * `pandas` needs to be installed to use `PanDatFactory`. This is the only additional package you need to install if you wish to build models with `PanDatFactory` (other than the optimization engine packages such as `amplpy` or `gurobipy`).
 * `xlsxwriter`, `openpyxl`, `xlrd`, `xlwt`, 
   * You will need to install these packages yourself to fully empower the `TicDatFactory.xls` attribute functionality.  
   * `xlsxwriter`, `openpyxl` and  `xlrd` should be installed for you if you install Python via [Anaconda](https://www.continuum.io/downloads). ``xlwt` is only used to write ".xls" files, so you probably don't need it.

* `pyodbc`, `pypyodbc`
  * You will need to install either `pyodbc` or `pypyodbc` package to empower the `TicDatFactory.mdb` attribute functionality.
  * The `mdb` attribute can be used to read and write Access .mdb/.accdb files.
  * For .accdb files, we recommend installing `pyodbc` and also running the [accdb_create_setup.py](https://github.com/ticdat/ticdat/blob/master/accdb_create_setup.py) supplemental set-up script. This is the preferred installation for allowing reading/writing of .accdb files. Note that accdb_create_setup.py won't be installed via the `pip install ticdat` step, so you will need to create this file yourself from this [link](https://github.com/ticdat/ticdat/blob/master/accdb_create_setup.py).

`ticdat` can also take advantage of the leading Python optimization and machine learning packages if they are installed. See [here](ticdat-and-Optimization) for more information.


  