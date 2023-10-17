## How to deal with conda config settings?

We have run across a couple of gotchas so far:
* when `channel-priority` is set to strict, we can encounter errors that can't be solved
* we typically want `pip-interop-enabled` whenever we start installing pip packages
* sometimes we want to switch to mamba as the solver (not all environments are solvable in conda)
* sometimes we want more fine-tuned control over which channels to use (only use the ones in the requirements files)

In particular, solver config settings will affect the behaviour of conda across systems. To make the behaviour shareable and more reproducible, we want to keep track of *some* config settings in the `.conda-ops` directory. We could technically do all of them, but many of the config settings are local and need to be kept that way (like paths to envs for example) and we don't want those to be checked in and shared. We mostly care about solver and channel config settings.

Conda looks for config settings in the global `.condarc` file and for each environment, it looks for a local `<env_path>/.condarc` file, and any flags specified at the command line. [The precedence is](https://conda.io/projects/conda/en/latest/user-guide/configuration/use-condarc.html) environment variables, command line, `$CONDARC` file, then local and global `.condarc` files (in parse order). We want to monitor and keep track of all of the solver config settings in a local `.condarc` file specified via `$CONDARC` and warn when any of the settings in other `.condarc` files are expected to be funky. 

Note: not everything seems to respect this precedence, in particular, $CONDARC isn't always taken into account. See this bug for instance: https://github.com/conda/conda/issues/9962.

## Solver and Channel config
(the master list is copied below from the conda documentation)

Here's the whitelist to start with (with options noted when we care about them):

Channel Configuration
* channels
* channel_alias
* default_channels
* override_channel_enabled: true
* allowlist_channels
* custom_channels
* custom_multichannels
* migrated_channel_aliases
* migrated_custom_channels
* add_anaconda_token
* allow_non_channel_urls
* restore_free_channel
* repodata_fns
* experimental

(leave out repodata_threads and fetch_threads)

* All of Solver Config


## Settings to make sure we explicitly ignore
By default we will ignore all of the ones we don't have in our whitelist. We will also warn when we find settings that aren't in the master list.

* croot
* envs_dirs
* pkgs_dirs
* root_prefix

## What flags to use in conda?

* `--override-channels`  lets you exclude `.condarc` channels: Do not search default or .condarc channels. Requires `--channel`.
* don't use strict channel priority (for the reason in [Issue #8](https://github.com/acwooding/conda-ops/issues/8)). In particular, if a package is added (by name but not version) to the defaults channel (which we have no control over), and we require a different version that used to only be available from another channel, it will fail to solve, breaking all notions of expected reproducibility behaviour. Need to find a way to use environment variables or something like it to invoke the `flexible` solve (since there is no flag for it)

* The `--prune` flag no longer does anything. Pruning is implicitly the
  standard behavior now as a result of the initial solver specs coming from
  explicitly requested specs. Conda will remove packages that are not explicitly
  requested and are not required directly or indirectly by any explicitly
  installed package. See https://github.com/conda/conda/blob/3cb5f7309df4e8cff875d8bb41d29a52fe9bc4f4/CHANGELOG.md?plain=1#L1563

## Master List of Channel and Solver Config Settings

(from https://docs.conda.io/projects/conda/en/latest/configuration.html)

```
# ######################################################
# ##              Channel Configuration               ##
# ######################################################

# # channels (sequence: primitive)
# #   aliases: channel
# #   env var string delimiter: ','
# #   The list of conda channels to include for relevant operations.
# # 
# channels:
#   - defaults

# # channel_alias (str)
# #   The prepended url location to associate with channel names.
# # 
# channel_alias: https://conda.anaconda.org

# # default_channels (sequence: primitive)
# #   env var string delimiter: ','
# #   The list of channel names and/or urls used for the 'defaults'
# #   multichannel.
# # 
# default_channels:
#   - https://repo.anaconda.com/pkgs/main
#   - https://repo.anaconda.com/pkgs/r

# # override_channels_enabled (bool)
# #   Permit use of the --overide-channels command-line flag.
# # 
# override_channels_enabled: true

# # allowlist_channels (sequence: primitive)
# #   aliases: whitelist_channels
# #   env var string delimiter: ','
# #   The exclusive list of channels allowed to be used on the system. Use
# #   of any other channels will result in an error. If conda-build channels
# #   are to be allowed, along with the --use-local command line flag, be
# #   sure to include the 'local' channel in the list. If the list is empty
# #   or left undefined, no channel exclusions will be enforced.
# # 
# allowlist_channels: []

# # custom_channels (map: primitive)
# #   A map of key-value pairs where the key is a channel name and the value
# #   is a channel location. Channels defined here override the default
# #   'channel_alias' value. The channel name (key) is not included in the
# #   channel location (value).  For example, to override the location of
# #   the 'conda-forge' channel where the url to repodata is
# #   https://anaconda-repo.dev/packages/conda-forge/linux-64/repodata.json,
# #   add an entry 'conda-forge: https://anaconda-repo.dev/packages'.
# # 
# custom_channels:
#   pkgs/pro: https://repo.anaconda.com

# # custom_multichannels (map: sequence)
# #   A multichannel is a metachannel composed of multiple channels. The two
# #   reserved multichannels are 'defaults' and 'local'. The 'defaults'
# #   multichannel is customized using the 'default_channels' parameter. The
# #   'local' multichannel is a list of file:// channel locations where
# #   conda-build stashes successfully-built packages.  Other multichannels
# #   can be defined with custom_multichannels, where the key is the
# #   multichannel name and the value is a list of channel names and/or
# #   channel urls.
# # 
# custom_multichannels: {}

# # migrated_channel_aliases (sequence: primitive)
# #   env var string delimiter: ','
# #   A list of previously-used channel_alias values. Useful when switching
# #   between different Anaconda Repository instances.
# # 
# migrated_channel_aliases: []

# # migrated_custom_channels (map: primitive)
# #   A map of key-value pairs where the key is a channel name and the value
# #   is the previous location of the channel.
# # 
# migrated_custom_channels: {}

# # add_anaconda_token (bool)
# #   aliases: add_binstar_token
# #   In conjunction with the anaconda command-line client (installed with
# #   `conda install anaconda-client`), and following logging into an
# #   Anaconda Server API site using `anaconda login`, automatically apply a
# #   matching private token to enable access to private packages and
# #   channels.
# # 
# add_anaconda_token: true

# # allow_non_channel_urls (bool)
# #   Warn, but do not fail, when conda detects a channel url is not a valid
# #   channel.
# # 
# allow_non_channel_urls: false

# # restore_free_channel (bool)
# #   "                 Add the "free" channel back into defaults, behind
# #   "main" in priority. The "free"                 channel was removed
# #   from the collection of default channels in conda 4.7.0.
# # 
# restore_free_channel: false

# # repodata_fns (sequence: primitive)
# #   env var string delimiter: ','
# #   Specify filenames for repodata fetching. The default is
# #   ('current_repodata.json', 'repodata.json'), which tries a subset of
# #   the full index containing only the latest version for each package,
# #   then falls back to repodata.json.  You may want to specify something
# #   else to use an alternate index that has been reduced somehow.
# # 
# repodata_fns:
#   - current_repodata.json
#   - repodata.json

# # use_only_tar_bz2 (NoneType, bool)
# #   A boolean indicating that only .tar.bz2 conda packages should be
# #   downloaded. This is forced to True if conda-build is installed and
# #   older than 3.18.3, because older versions of conda break when conda
# #   feeds it the new file format.
# # 
# use_only_tar_bz2:

# # repodata_threads (int)
# #   Threads to use when downloading and reading repodata.  When not set,
# #   defaults to None, which uses the default ThreadPoolExecutor behavior.
# # 
# repodata_threads: 0

# # fetch_threads (int)
# #   Threads to use when downloading packages.  When not set, defaults to
# #   None, which uses the default ThreadPoolExecutor behavior.
# # 
# fetch_threads: 5

# # experimental (sequence: primitive)
# #   env var string delimiter: ','
# #   List of experimental features to enable.
# # 
# experimental: []

# ######################################################
# ##               Solver Configuration               ##
# ######################################################

# # aggressive_update_packages (sequence: primitive)
# #   env var string delimiter: ','
# #   A list of packages that, if installed, are always updated to the
# #   latest possible version.
# # 
# aggressive_update_packages:
#   - ca-certificates
#   - certifi
#   - openssl

# # auto_update_conda (bool)
# #   aliases: self_update
# #   Automatically update conda when a newer or higher priority version is
# #   detected.
# # 
# auto_update_conda: true

# # channel_priority (ChannelPriority)
# #   Accepts values of 'strict', 'flexible', and 'disabled'. The default
# #   value is 'flexible'. With strict channel priority, packages in lower
# #   priority channels are not considered if a package with the same name
# #   appears in a higher priority channel. With flexible channel priority,
# #   the solver may reach into lower priority channels to fulfill
# #   dependencies, rather than raising an unsatisfiable error. With channel
# #   priority disabled, package version takes precedence, and the
# #   configured priority of channels is used only to break ties. In
# #   previous versions of conda, this parameter was configured as either
# #   True or False. True is now an alias to 'flexible'.
# # 
# channel_priority: flexible

# # create_default_packages (sequence: primitive)
# #   env var string delimiter: ','
# #   Packages that are by default added to a newly created environments.
# # 
# create_default_packages: []

# # disallowed_packages (sequence: primitive)
# #   aliases: disallow
# #   env var string delimiter: '&'
# #   Package specifications to disallow installing. The default is to allow
# #   all packages.
# # 
# disallowed_packages: []

# # force_reinstall (bool)
# #   Ensure that any user-requested package for the current operation is
# #   uninstalled and reinstalled, even if that package already exists in
# #   the environment.
# # 
# force_reinstall: false

# # pinned_packages (sequence: primitive)
# #   env var string delimiter: '&'
# #   A list of package specs to pin for every environment resolution. This
# #   parameter is in BETA, and its behavior may change in a future release.
# # 
# pinned_packages: []

# # pip_interop_enabled (bool)
# #   Allow the conda solver to interact with non-conda-installed python
# #   packages.
# # 
# pip_interop_enabled: false

# # track_features (sequence: primitive)
# #   env var string delimiter: ','
# #   A list of features that are tracked by default. An entry here is
# #   similar to adding an entry to the create_default_packages list.
# # 
# track_features: []

# # solver (str)
# #   aliases: experimental_solver
# #   A string to choose between the different solver logics implemented in
# #   conda. A solver logic takes care of turning your requested packages
# #   into a list of specs to add and/or remove from a given environment,
# #   based on their dependencies and specified constraints.
# # 
# solver: classic
```