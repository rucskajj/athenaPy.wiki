athenaPy is a python package for reading raw data output by the [Athena (C-Version)](https://github.com/PrincetonUniversity/Athena-Cversion) hydrodynamics simulation suite. See also [my public version](https://github.com/rucskajj/athena-mcmaster) of the Athena repo which includes self-gravity with the particles module.

The routines allow you to bring in the simulation data as a numpy array or a dictionary of numpy arrays into your python analysis scripts. There are three submodules:

* **bin** for reading .bin files, which are in raw binary format
* **tab** for reading .tab files, which are in ASCII format
* **lis** for reading .lis files, which are lists of particle data in raw binary format

Included in [`scripts/`](https://github.com/rucskajj/athenaPy/tree/main/scripts) are some simple python scripts with expansive comments which demonstrate how to use the main routines.

A list of the routines with documentation is available [here](https://rucskajj.github.io/athenaPy/).

# Installing athenaPy

The core routines in athenaPy depend only on numpy, any recent version will do. Note this is a python3 package. The sample scripts use matplotlib to produce some demonstrative plots.

To download and use athenaPy, simply clone this repository and then include the cloned `athenaPy` folder in your PYTHONPATH environment variable.