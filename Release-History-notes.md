The release history notes were lost during the migration from the old github repo.  Reproducing them here.

----

v0.2.16
@snelson3 snelson3 released this on Aug 20, 2018 · 6 commits to master since this release

Add pandatfactory

Better AMPL support

Documentation now available at opalytics.github.io/opalytics-ticdat

----

v0.2.15  …
update version so pypi description can be updated

----

v0.2.13
@snelson3 snelson3 released this on Apr 11, 2018 · 161 commits to master since this release

 * Fixed some minor opalytics connectivity issues. (I believe opalytics is in the 0.2.12 release, so "added opalytics" is not appropriate for the 0.2.13 release notes.).
 * Documentation and example improvements.
 * Added the gurobi_env subroutine. This is needed for supporting Gurobi's DRM on the OCP. For normal Python installations, gurobi_env() just returns gurobipy.Env().
 * Improved the create_tic_dat runtime for nearly all file types.
 * Added the amplpy convenience routines to support AMPL connectivity. See TicDatFactory.copy_to_ampl, TicDatFactory.set_ampl_data, TicDatFactory.copy_from_ampl_variables and also ampl_format.
 * Insured that warnings are printed when tables cannot be found reading from Excel, .csv or .json files. (The database file readers (Access and SQLite) throw exceptions for missing tables).

----

v0.2.12
@snelson3 snelson3 released this on Jan 16, 2018 · 285 commits to master since this release

-> version attribute
-> handle infinity in xlsx files similar to SQLite and the Opalytics Platform
-> miscellaneous fixes

----

v0.2.8
@snelson3 snelson3 released this on Jun 23, 2017 · 323 commits to master since this release

-> Better examples
-> Lingo Bugfixes
-> 3.6 Compatibility fixes

----

v0.2.7
@snelson3 snelson3 released this on Jun 14, 2017 · 346 commits to master since this release

--> OPL Bugfixes
--> Constrained programming example for OPL

----

v0.2.6
@snelson3 snelson3 released this on Mar 17, 2017 · 469 commits to master since this release

--> support for running OPL Solvers

----

v0.2.5
@snelson3 snelson3 released this on Mar 7, 2017 · 518 commits to master since this release

--> Model class for MIP engine wrapping
--> row predicate functionality
--> json support

----

v0.2.4
@snelson3 snelson3 released this on Nov 9, 2016 · 644 commits to master since this release

fixes for xpress

----

v0.2.3
@snelson3 snelson3 released this on Nov 7, 2016 · 653 commits to master since this release

Added the equivalent of convert_float logic for Excel reading
Added the Model class for building MIP-engine-agnostic MIPs

----

v0.2.2
@snelson3 snelson3 released this on Aug 29, 2016 · 703 commits to master since this release

 * adds command line interface
 * adds support for data types for primary key fields
 * bug fixes

----

bug fixes related to writing .accdb files
@snelson3 snelson3 released this on Jul 22, 2016 · 744 commits to master since this release

Merge pull request #62 from opalytics/develop

accdb functionality now fully enabled


----

v0.2.0
@snelson3 snelson3 released this on Jul 8, 2016 · 765 commits to master since this release

Ticdat is now on Pypi!

