Add notes here  to prep for the 0.2.23 release

- PanDatFactory.xls.write_file creates "We found a problem with some content" #179
- example code has minor improvements
- fixed minor bug in write_schema for PG so that default values are written to PG even when include_ancillary_info is False.
- changed write_schema so that a datetime data typed column with a string default and a text PG column type will retain the default.
- write_data accepts table specific context manager (Foresta uses [here](https://github.com/decision-spot/roundoff_helper/issues/10))

Will fix these in this release

- clone_add_a_column has a bad argument check #184
- faster_df_apply cleaned up a bit for newer pandas #182
- replace roundoffconnect with dspotconnect and use the -f argument #181
- TypeError: '<' not supported between instances of 'str' and 'int' #173



# documentation notes from Sam

Here is the old email from Sam, June 19 2022.

----

> I think you edit the pydocmd.yml file in the repo.

> Then run the following commands to update the wiki site

> Make sure you have pydocmd installed ("pip install pydoc-markdown")

> Checkout the branch you want to use the documentation on

> CD to the "docs" folder.

> run "pydocmd build"

> run "pydocmd gh-deploy"

> When it's done running the "gh-pages" branch of ticdat should have been updated.

> Thats all I remember, but this is the documentation tool we use, so their site probably has more useful info https://github.com/NiklasRosenstein/pydoc-markdown

---

Problem here is that running `pip install pydoc-markdown` doesn't install a `pydocmd` file in `anaconda3/bin`, it installs a `pydoc-markdown` file. And the links Sam references has a documentation link [here](https://niklasrosenstein.github.io/pydoc-markdown/api/cli/) which seems inconsistent with his 2022 email instructions.

So, are Sam's instructions relevant to some older version? A bit of Goggling indicates that maybe its from [here](https://pypi.org/project/pydoc-markdown/2.1.3/). Indeed when I did `pip install pydoc-markdown==2.1.3` it seemed to create the right file in the `anaconda3/bin` dir. 

