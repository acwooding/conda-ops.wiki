## conda requirements
Conda deals with python and non-python requirements, and therefore has its own way of parsing and keeping track of requirements. We'll want to match this when we can. It's worth noting that it's not exactly [PEP 508](https://peps.python.org/pep-0508/) compliant as explained here: https://github.com/conda/conda/issues/2071. 

The way to handle requirement parsing here is to use the `MatchSpec` class from [`conda/conda/models/match_spec.py`](https://github.com/conda/conda/blob/main/conda/models/match_spec.py) so that we're always consistent with the version of conda being used. 

## pip requirements
However, we also manage pip requirements using `conda run pip` so it makes sense to follow PEPs for those. This is implemented in the `Requirements` class of the [`packaging` library](https://packaging.pypa.io/en/stable/requirements.html) so we can use that for pip requirements. 

## What should be true about the requirements file and lock file? 

* There is only one entry for a given requirement (not multiple entries with possibly different version constraints)
  * When there is more than one entry specified in `reqs add` or in the file, revert use the version that takes precedent based on the conventions for conda and pip respectively.
* Requirements should be specified appropriately as per `MatchSpec` (for conda requirements) and `Requirements` (for pip requirements)

## Checking consistency of requirements and the lock file? 

* if a requirement is specified in the requirements file, its name is is the lock file
* the version constraints of the requirement are satisfied by the version in the lock file

Do we care to support stricter pins that version in the requirements file? We'll see. 

## Known CLI issues with adding and removing requirements
Since versions are often specified using the `>` and `<` symbols, if the a forgets to add quotes around the requirements, the special symbols will be interpreted by bash before the arguments get to python. This means we need to find a way to always insist on adding quotes when adding requirements. 
