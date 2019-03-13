 My thinking is to maintain this page "blog style". I.e. most recent change summary on top, and older release notes scrolling backwards through time below that. I don't want to clutter the wiki name space with a lot of release notes.

Commit summary since #[211](https://github.com/opalytics/opalytics-ticdat/pull/211). This  commit bumped to 0.2.16 (we skipped 2.1.14, 0.2.15). The work in progress release notes (for 0.2.17 are thus in the section below.

------------------

Added `as_table` argument to `PanDatFactory.find_foreign_key_failure`


_thus endeth the 0.2.17 Release Notes_

------------------
## Release 0.2.16 Below

Various example improvements (#[204](https://github.com/opalytics/opalytics-ticdat/pull/204) )

Improved foreign key functionality by adding X-to-many foreign key support. 

Worked on the little league example (which uses the enhanced foreign key functionality).

Added better support for data type, data predicate and foreign key failures for primary-key-less fields.

`PanDatFactory` as pure-`pandas` approach to model building, and examples using `PanDatFactory` and `amplpy` together.

------------------

## Release 0.2.13 Below

Commit summary since #[169](https://github.com/opalytics/opalytics-ticdat/pull/169). That commit bumped to 0.2.12, so this page currently holds the 0.2.13 release notes.

* Fixed some minor `opalytics` connectivity issues. (I believe `opalytics` is in the 0.2.12 release, so "added `opalytics`" is not appropriate for the 0.2.13 release notes.).
* Documentation and example improvements.
* Added the `gurobi_env` subroutine. This is needed for supporting Gurobi's DRM on the OCP. For normal Python installations, `gurobi_env()` just returns `gurobipy.Env()`.
* Improved the `create_tic_dat` runtime for nearly all file types.
* Added the `amplpy` convenience routines to support AMPL connectivity. See `TicDatFactory.copy_to_ampl`, `TicDatFactory.set_ampl_data`,  `TicDatFactory.copy_from_ampl_variables` and also `ampl_format `.
* Insured that warnings are printed when tables cannot be found reading from Excel, .csv or .json files. (The database file readers (Access and SQLite) throw exceptions for missing tables).