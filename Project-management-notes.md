# making a new release
 
From the project management page, yanking a version appears to be something you can do from the GUI. To upgrade to a new version, you follow the instructions from [here](https://gist.github.com/arsho/fc651bfadd8a0f42be72156fd21bd8a9). The PyPi GUI has Create API token option. It is (like all tokens) just visible from that initial screen, so I remove it after creation. Scope of "project ticdat" is fine.

## Dec 7 2026 notes on making a new release

It was simple enough (following notes below) that I don't have anything to report. 

## April 1 2025 notes on making a new release

I encountered [this](https://stackoverflow.com/questions/79408101/what-is-the-correct-way-of-specifying-the-license-in-pyproject-toml-file-for-a-n) problem. So I did `python -m pip install "twine==6.0.1"`. Sadly, I hit a different problem 

> ERROR    InvalidDistribution: Metadata is missing required fields: 

Luckily, [Chat](https://chatgpt.com/share/67ec8039-47a0-8005-bd8d-c01a7907ca6e)  walked me through a fix. To simplify that outcome, here is my advice for the next time.

* Use older `twine` (since it worked this time). Again, `python -m pip install "twine==6.0.1"`
* Go to root of project.
* `pip install -e .` (Don't think we need this, but it smoke tests)
* `pip install --upgrade build` (won't hurt, don't think we need)
* `python setup.py sdist bdist_wheel`
* (optional, untested, suggested by chat) `python -m twine check dist/*`
* `python -m twine upload dist/*`
  * Enter the PyPi API key here. Its a cludgey interface, just copy it in. 

# making the documentation

# Updating TicDat’s online documentation

1. Install the documentation tool version that provides `pydocmd`:

   ```bash
   python -m pip install pydoc-markdown==2.1.3
   ```

2. Check out the branch containing the code and docstrings you want to publish.

3. Change into the documentation directory:

   ```bash
   cd /Users/pjc/src/ticdat/docs
   ```

4. Build the documentation:

   ```bash
   pydocmd build
   ```

5. If the build succeeds, publish:

   ```bash
   pydocmd gh-deploy
   ```

This generates the documentation, pushes it to the repository’s `gh-pages` branch, and updates [the online documentation](https://ticdat.github.io/ticdat/) shortly afterward.

These commands worked in our Python 3.14 environment. The warning “Version check skipped: No version specified in previous deployment” did not prevent publication.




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

