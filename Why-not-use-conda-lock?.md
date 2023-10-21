Some drawbacks: 

1) It adds complexity and extra steps to the installation of the `conga-ops` plugin. The installation for `conda-lock` needs to be in an isolated environment, installed via `pipx` or `condax` (or else dependency conflicts may arise) which introduces new dependencies that we don't want to be forcing people to install in their base conda environments (which is where the plugin must be installed). These are, `pipx` or `condax`, and `conda-lock` itself.
2) `conda-lock` shells out to `conda` and so while they do a great many things well, this does mean that it isn't tied to the `conda` that is calling the plugin necessarily and this can turn into a mine field (this is why the `pipx` and `condax` admonition for installation)
3) the rollback to solving from a timestamp is not something that we could easily do if we're using `conda-lock` directly since we'd need to modify the code

Another option is to vendor it, or large chunks of it. I'm open to this. And `poetry as well. Which `conda-lock` does so we wouldn't need to do both. 

Benefits of `conda-lock`: 
* it can handle the lock file format and our lockfiles would be compatible and interchangeable with theirs (admittedly there is probably more benefit to matching `poetry` in this than `conda-lock` as there is a much wider user base for `poetry`)
* they have lots of munging code for changing file formats and for handling all of the environment variables and config for invoking `conda`. We don't want to reinvent this. 