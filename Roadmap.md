## Features

### Environment Staging
Currently lockfile generation always happens on a fresh environment and installs packages in order specified by the `channels` section of the `environment.yaml`. It then add `pip` based requirements.

The environment is then updated or (re-)created (depending on if there are things in the environment that aren't in the lockfile). 

This can be cumbersome and slower than we need it to be. Once `pip` is being used on top of `conda` this is the only way to ensure that environments won't break. However, if no `pip` is being used, then uninstalling from the environment could be an option that we can manage through a staging process, so instead of a fresh environment, use the existing environment and modify it accordingly. 

I'd eventually like to figure out if we can do some staging with pip as well, but I won't ask for that in the first go. 

### Multiple Environments
`conda-ops` only manages one environment per project. We want to be able to handle multiple environments per project. Because it's easy to delete and re-install from the lockfile, the cost of having a lot of conda environments goes way down. We want it to be able to handle `dev` and `test` environments as a super-set of the usual environment, and also give the option for other custom environments (e.g. different python versions and so forth)

### `conda ops import -f location/of/requirements/file`
Or even possibly `conda ops import -p location/of/another/conda-ops/project`. I'm not sure if this should be a replacement of `conda ops init` or something that you do one step after it. This would let you import a requirements file (or wholesale import the conda-ops settings and configuration but update the name and/or prefix accordingly) to the new project.

### Use a cookie-cutter to give it a project structure
Like poetry, we can include a default minimal project structure. But maybe you want to use your own template. We may want to use a cookie-cutter at init for this (optionally, because otherwise cookie-cutter becomes a dependancy). This will let us merge `conda-ops` with `easydata` nicely.

## Clean Up/Technical Debt

### Improve path handling of requirements
#### Fixing the API/CLI for `.` and `..` 
`conda ops install/add -e path` adds the line `-e path` to the requirements file (similarly for `--pip` without the `-e` in the file). When `conda ops sync` runs, it resolves `path` from where you ran the `conda ops sync` command. We need to decide how to resolve `path`. The basic solution should probably be resolving it from the location of the requirements file if using `conda ops add`, but if using `conda ops install` it makes since to resolve from the location of the `conda ops install` command and to update the requirements file accordingly. 

#### Fixing handling of paths that are **not** relative to the `project_dir`
We don't want to check in anything to git that is not shareable. Suppose I `conda ops install absolute_path`. This is not shareable across machines. We'll want to store this `absolute_path` in a local lookup and have a way to easily create a local lookup when on a new machine (I.e. when the lookup value is missing). 

### Streaming pip output
We capture and don't stream this because I was redirecting the output to parse it instead of using `--report` at one time in the past. This was obviously not ideal and fragile, and admittedly `--report` is still experimental so its API may change under us at any time. Notwithstanding all this, we don't need to capture the output anymore. Streaming the output would be desirable since you can see what's going on and that things are still working.

### Stop using files for managing intermediate environments
Since I borrowed from easydata when starting this, I use the `split_requirements.py` code out of the box at first. In `easydata` we used a `Makefile` to managed the installation steps so we needed these files at each stage. We don't need these intermediate requirements files for `conda-ops`. Similarly, there are temporary files that get used for lockfile generation. These should probably get packaged up into requirements/lockfile handling objects instead (and have them optionally be written out if troubleshooting is necessary). 

### Log handling
`conda` catches and duplicate `ERROR` and now `WARNING` level messages. Decide how we want to integrate our logging with `conda` (and how dependant on it we want to be). If we disable the conda logger, then we don't get the output if something goes wrong in a conda call (which we need). If we only use their logger, then we lose some control and have to worry about backwards compatibility if something breaks. 

### Handling new conda config settings
We track all of the conda config settings so we can see what's new and add them if needed. The problem with how we currently do this is that `conda` doesn't handle version upgrades to its .condarc files gracefully. That is, `.condarc` files are not backwards compatible and `conda` will barf on an unrecognized key. This makes it hard to track new channel or solver config settings without making things break from a friend who is running an older version of conda. Decide what to do here and how to handle this. Also, while config keys used to be pretty stable, lately they've been adding new config keys at nearly every conda version update.