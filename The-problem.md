# Problem

Creating, maintaining and not breaking python environments is messy and complicated.

Every user story below came from a pain point encountered by a real human being. 
1. **I never want to have to think about the environment. I want it to just work.** (Data Scientist/Researcher)
   * When someone hands me their code and I want to run it, I don't want to spend hours trying to build a working environment (e.g. person-to-person deployment)
   * When I deleted an old environment because it was taking up too much space, but now I want to run some code from 6 months ago that used that environment and I can't get it to work anymore. (e.g. future-me deployment)
   * When I want to collaborate with others who don't have the same compute setup as I do (e.g. across team/workshop deployment)
   * When I update to a new version of a library I use to get the latest features I don't want to break everything and spend hours debugging what happened.
   * When I get a new computer and want to pick up where I left off. 
   * When a downstream dependency updates, I don't want to have to figure out what broke my environment creation. 
2. **I never want to have to debug someone else's environment when they're trying to run my library/package/example.** (Maintainer/Consultant)
   * When a beginner user tries to install my code, there is a one-two liner for setting up the environment and it "just works". The burden of trying to debug their install so they can use my library is not on me. 
   * When I deliver a solution to a client I want it to "just work" in cases when I don't have control over how they deploy the solution (when containerization is not an option).
3. **I want my team, organization or events to focus on what they are experts at, not spending their time trying to set up or debug their compute environment. Also, storing a ton of conda environments gets expensive.** (Manager/Organizer)
   * When we run a BYOC event, we want all participants to be up and running shared code in < 15 minutes.
   * When we're not actively using a conda environment, we want to be able to delete it, knowing that we can rebuild it when we need to. The biggest space suck we have is conda environments, especially now that we have at least one per project. 
   * When we're demoing our work around the org, we want it to be easy for others to pick up our work and start to use it without having to worry about installation and environment issues. Including non-python dependencies.


## What problems are we not solving?

Situations that are better served by a containerized solution, in particular, situations where all the users are able to work off of the same compute infrastructure, and where sharing across platforms and architectures is not typical or critical. In these cases, there may be better solutions within a completely containerized production environment that will be delivered to a client and maintained by an MLOps team. 

## Existing Alternatives

### Package and environment installers/managers

* pip
* venv
* pipenv
* conda
* poetry
* flit
* pdm
* hatch
* [pip-deepfreeze](https://pypi.org/project/pip-deepfreeze/)

"Toy" examples
* [rye](https://github.com/mitsuhiko/rye)
* [posy](https://github.com/njsmith/posy)

### Containerized solutions

* [conda-store](https://github.com/Quansight/conda-store)
* docker

### Related tools
* conda-lock
* pip-tools
* pipx and condax
* tox (virtual environment management for testing)

### Examples outside of python

* Javascript: [npm](https://www.npmjs.com)
* Rust: [cargo](https://github.com/rust-lang/cargo)
* Ruby: [gem](https://rubygems.org)
* PHP: [composer](https://getcomposer.org)
* [yarn](https://yarnpkg.com)
* [nix](https://nixos.org)

# Customer Segments

As per the user stories:

* Data Scientists and Researchers who want to focus on the work and not waste their time messing with environments
* Maintainers who don't want to spend their time supporting installation issues for possible users
* Team Managers and Workshop Organizers who want their teams/participants to focus more on the work and less on "How to get to a common start line"

## Early Adopters

Researchers and data scientists who are intermediate level at python/coding. They go to pydata and/or scipy, they follow the community online, they code enough and get frustrated enough with conda environments to want a solution, but they aren't yet sophisticated enough (or don't yet care enough) to write their own workaround solution. They would love something out-of-the-box that will "just work" for them. 

Maintainers have the biggest headache. They have a 1-to-many problem. But to work for them it has to be easy-to-use for the beginner data scientist, because they don't want to have to educate them. With excellent UX and onboarding available online, this would be the next phase of adopters. 

# Solution

Provide a simple, easy-to-use solution to the confusing, complex, and complicated python packaging and environment nightmare that "just works" for (data) scientists. 

Features of a solution

* Upgradeable
* Flexible
* Shareable
* Reliable 
* Reproducible (enough)
* Easy-to-use
* Easy-to-learn
* It "just works"
* Transparent and easy to reason with (human and machine readable)
* Debuggable
* Supports almost all platforms and architectures
* Extends beyond pure python dependencies

Nice to have (not necessary at the start)
* Package roll-back by time (as in, only use packages that were available at that time)
* Supports import from other package manager file formats
* Can automagically infer an environment from notebooks/code if it is not yet specified
* Consistent with Python PEPs (to the extent possible)

## Related PEPs
PEP that are either directly related or related because of the motivations and discussion around package and environment management.

* [PEP 440 – Version Identification and Dependency Specification](https://peps.python.org/pep-0440/)
* [PEP 517 – A build-system independent format for source trees](https://peps.python.org/pep-0517/)
* Rejected: [PEP 582 – Python local packages directory](https://peps.python.org/pep-0582/)
* [PEP 621 – Storing project metadata in pyproject.toml](https://peps.python.org/pep-0621/)
* Rejected: [PEP 665 – A file format to list Python dependencies for reproducibility of an application](https://peps.python.org/pep-0665/) Possible successor: [How should a lockfile PEP (665 successor) look like?](https://discuss.python.org/t/how-should-a-lockfile-pep-665-successor-look-like/17690)
* [PEP 658 – Serve Distribution Metadata in the Simple Repository API](https://peps.python.org/pep-0658/)
* Draft: [PEP 711 – PyBI: a standard format for distributing Python Binaries](https://peps.python.org/pep-0711/)

# References

* [Python Packaging User Survey](https://drive.google.com/file/d/1U5d5SiXLVkzDpS0i1dJIA4Hu5Qg704T9/view) Survey by PyPA in late 2022
* [Python Packaging Strategy Discussion - Part 1](https://discuss.python.org/t/python-packaging-strategy-discussion-part-1/22420)
* [How to improve Python packaging, or why fourteen tools are at least twelve too many](https://chriswarrick.com/blog/2023/01/15/how-to-improve-python-packaging/)
* [Should Rye exist?](https://github.com/mitsuhiko/rye/discussions/6)
   * Some things that would make a real `rye` work:
      * A standard for declaring development dependencies
      * A standard for how local dependencies should work
      * A proper lockfile standard
      * A way to fetch metadata from indexes, without having to fetch wheels
      * Unzippable binary distributions of all major Python interpreters on all major platforms
      * A standard for declaring basic scripts and tools in pyproject.toml

* [Thoughts on the Python packaging ecosystem](https://pradyunsg.me/blog/2023/01/21/thoughts-on-python-packaging/)
* [Should You Use Upper Bound Version Constraints?](https://iscinumpy.dev/post/bound-version-constraints/)
* [Restoring Execution Environments of Jupyter Notebooks](https://neverworkintheory.org/2023/03/23/restoring-execution-environments-of-jupyter-notebooks.html)
