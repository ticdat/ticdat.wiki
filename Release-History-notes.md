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

