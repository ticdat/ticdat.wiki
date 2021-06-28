[Initial Example](3-Beginner-ticdat-initial-example)
# Command Line Example
The [next](https://github.com/ticdat/ticdat/tree/master/examples/beginner_ticdat/command_line_example) stage in `ticdat` evolution addresses the earlier point - "the satellite files are so short that one wonders if there is some way to simply avoid them altogether". In fact, there is such a way - you add a command line interface to the [diet.py](https://github.com/ticdat/ticdat/blob/master/examples/beginner_ticdat/command_line_example/diet.py) file. 

I suspect that people who are intimidated by `ticdat` are often scared off by this issue. My sense is that I made a pedagogical mistake by omitting the satellite file examples until recently. There is certainly nothing wrong with the satellite file technique. In fact, I have encountered real world situations where I needed to munge the data when reading from .csv or Excel in ways that aren't automatically addressed by `ticdat`, and thus a satellite file of some sort was useful in some capacity. 

I also think that some people are put off by seeing `if __name__ == "__main__":` in an example file. I admit, it looked a little scary the first time I saw it, but this is normal Python. It's backed up by a mountain of [hive mind support](https://www.google.com/search?q=if+__name__+%3D%3D+%22__main__%22&rlz=1C5CHFA_enUS585US585&oq=if+__name__+%3D%3D+%22__main__%22&aqs=chrome..69i57j0l7.3143j0j7&sourceid=chrome&ie=UTF-8). I certainly have no regrets with aligning `ticdat` pedagogy with normal Python, since the advantage of doing so is exactly the massive number of useful hits the Google search yields. 

At any rate, the diet.py file here works like this - when run from the command line, the `standard_main` function is called. This function parses the command line arguments, so that if you execute

```python diet.py -i diet.xls -o solution.xls```

then it is the same result (with slightly better error messages) as launching `dietxls.py`.  Similarly, running

```python diet.py -i diet.db -o solution.db ```

is equivalent to launching `dietsql.py`. The `standard_main` functionality has evolved over the years to be a lot less readable (since it now supports "action functions" as well as `solve`) so I link [here](https://github.com/ticdat/ticdat/blob/v0.2.5/ticdat/utils.py#L23) to one of the earlier versions. As you can see, all it does is read the `-i` and `-o` arguments from the command line, and then make a guess as to the file type from the file extension. It also looks for duplicates before reading the files.

(As an aside, note that a `TicDat` object cannot represent a duplicated row in memory, so `standard_main` checks for duplicates prior to reading. The `PanDatFactory` command line functionality works a little differently). 

Note that there is no need for a `dietdata.py`, but instead I included a [diet.json](https://github.com/ticdat/ticdat/blob/master/examples/beginner_ticdat/command_line_example/diet.json) file. So running 

```python  diet.py -i diet.json -o solution.xls ```

will read from `diet.json` and write to the Excel file `solution.xls`. JSON files can be difficult to generate by hand, but the `ticdat` JSON file readers are smart enough to recognize the "list of lists" format shown here.`ticdat` can also read from the JSON format that `pandas` uses, which is a little harder to generate by hand.

[Data Integrity Example](5-Beginner-ticdat-data-integrity-example)