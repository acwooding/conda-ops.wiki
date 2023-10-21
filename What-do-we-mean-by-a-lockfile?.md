## What do we mean by lockfile?

For our use cases as in [[The Problem]], we need to be able to:
* have an easy to use "I never have to think about it" environment workflow
   * allow for all common use cases for adding things to the environment (include pip installing of sdists both locally and through urls and editable installs)
* it can't be noticeably slower than what I already do
   * don't automatically solve for all platforms or solve too much too often
* recreate an existing environment from 6 months ago on my same machine and get the code to run reliably
   * be able to reproduce the installation requirements to the installer in a reliable way that doesn't require resolving (modulo changes to editable installs and build changes coming from sdists)
* easily create a working environment for code that's shared with me (with the same platform and then across common platforms)
   * generate a complete list of installation requirements that doesn't require resolving for all common platforms when sharing an environment with code
* easily and transparently debug any out-of-sync errors between the requirements, the lock file and the environment
   * the lock file should be human and machine readable and easy to compare in git diffs
* easily and transparently debug any breakages due to downstream dependency updates
   * be able to compare lock files and debug what has changed

This is a loose version of reproducibility, let's call it *practical reproducibility*. In terms of the variety of meanings of lock files we need:
* the lock file includes the installation requirements for conda+pip to install, that means the conda packages are fully specified, anything from wheel is fully specified, and sdists are pinned to a specific commit/permalink (we can possibly ask for more from sdists, but since there is no python tooling for guaranteeing reproducible builds of sdists at this time, we are asking for a looser definition of reproducibility here)
* the contents of the lock file meet the specified requirements compatibly and consistently - no further resolving is required by conda or pip (with the possible exception of sdists containing non-python dependencies)
* we allow for installation of editable modules and recognize that those are by nature constantly changing and not reproducible in the same way as pinned builds
* we are not asking for reproducible builds or requiring perfect byte-by-byte reproducibility, and we are not asking for the built and installed packages to be identical, just practically equivalent for all intents and purposes. As in, on the same architecture, we are running the same versions of the same packages. On another architecture, I'm running similar versions of the same packages where the results that I get are consistent with the results that I get on another architecture. The resulting environments are practically, if not perfectly, the same.

This seems to be the level of `conda-lock` and `poetry`. Some other options like `pip-tools` seem to not support sdists (this may have changed since the things I read). 

Some references from the PEP 665 conversation: what is a lock file and what do we mean by it? What are we using it for?
* https://discuss.python.org/t/how-should-a-lockfile-pep-665-successor-look-like/17690/20
* A particular use case: https://discuss.python.org/t/how-should-a-lockfile-pep-665-successor-look-like/17690/23
* And an argument for the kind of locking we're looking at using (and what poetry effectively uses): https://discuss.python.org/t/how-should-a-lockfile-pep-665-successor-look-like/17690/82