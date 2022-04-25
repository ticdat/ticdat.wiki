[Command Line Example](4-Beginner-ticdat-command-line-example) 
# Data Integrity Example

So let's assume that nobody is afraid of `if __name__ == "__main__"` anymore, and revisit the prior [page](3-Beginner-ticdat-initial-example), back to where I said - 

> These scripts looked like they would give poor error messages (or maybe no error messages at all) if they were pointed at poorly formatted input tables.

You probably won't be surprised if I told you that the beginner ticdat example set doesn't address all possible data problems with the diet example. Problems like missing table names, missing field names, and fields out of sequence have been addressed. By what if the "Min Nutrition" is bigger than the "Max Nutrition"? How about if there is a null entry for the cost of given food? What if there is a row in nutrition quantities which has a "Category" entry that doesn't match up with the categories table?  These are all important data requirements that ought to be validated before the solve process runs.

### This sounds like too much work

A natural reaction to this line of questioning is often "wait, you really want to check all the preconditions of `solve`?". This depends on what you mean by precondition. If you understand optimization, then you realize that validating whether or not the input data can generate a feasible solution is essentially the same mathematical problem as finding the optimal solution, so obviously we can't go that far. But the sort of sanity checks we describe above are in a very different category. Rather than let the perfect be the enemy of the good, lets perform data checks that are mathematically simple and obvious.

Moreover, a big difference between academic and professional data science is the type of data you encounter. In school, the professor insures you are fed clean data. In business, you have no such guardian. You should expect the people that payyou to rely on you to sanity check the data you consume. After all, data sets that throw strange exceptions, or that generate inexplicable infeasible results for what eventually turns out to be trivial reasons, are going to be your problem. It behooves you to write some extra code now and thus minimize your workload later.

### ticdat makes this easy

Luckily, once you have defined your `input_schema`, then `ticdat` makes it relatively easy to define the sanity tests for your input data. To see this, we examine the "real" [diet.py](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/diet/diet.py) example. Here, you can see that `input_schema` has been enhanced with calls to `add_foreign_key`, `set_data_type` and `add_data_row_predicate`. These subroutines do not prevent the creation of a `TicDat` object with dirty data, but they do enable the data scientist to easily find dirty data using `find_foreign_key_failures`, `find_data_type_failures`, and `find_data_row_failures`, which `diet.py` is doing inside the `solve` subroutine with `assert` statements. 

To read more on this subject, please consult the notebooks [here](https://github.com/ticdat/ticdat/blob/master/examples/gurobipy/diet/ticdat_and_dirty_data.ipynb) and [here](https://github.com/ticdat/ticdat/blob/master/examples/expert_section/amplpy/diet/ticdat_and_dirty_data.ipynb).

### Roundoff makes this slick

Roundoff has actually integrated the dirty data checks into its web-browser GUI. Imagine a user who has a 10,000 record data set with just 4 dirty data records. A `ticdat` app deployed on Roundoff will solve this "needle in the haystack" problem quite easily.  The user need only load the data onto Roundoff and run "Solve" (or "Validate"). to populate the data integrity sub-schema below.

![roundoff_slick_1](https://user-images.githubusercontent.com/5625059/165179215-fc943e92-eb00-4d0f-8c73-3d3f458cc46f.png)

![roundoff_slick_2](https://user-images.githubusercontent.com/5625059/165179245-62f1fb62-2bc9-4d3d-947e-4fc89b4243c8.png)

As an aside, the Roundoff ticdat app generator completely ignores any command line functionality, so if the [previous section](https://github.com/ticdat/ticdat/wiki/4-Beginner-ticdat-command-line-example) irritated you, you can happily use the satellite file technique and just upload the "pure" engine file.  

[Pandas and ticdat](6-Beginner-ticdat-pandas-and-ticdat)