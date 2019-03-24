# Installation of NiftyMIC

### Requirements and Dependencies

* [CMake][cmake] (Tested versions: 3.6.2, 3.8.1, 3.9.0)
* [Boost][boost] (Tested versions: 1.41, 1.58, 1.64)
* [Installation of ITK_NiftyMIC][itkniftymic]
* [Installation of SimpleReg dependencies][simplereg-dependencies]
* [Installation of fetal_brain_seg][fetal_brain_seg] for automatic fetal brain segmentations (optional)
* The use of a Python virtual environment is recommended


### Installation
Clone the NiftyMIC repository by
* `git clone git@github.com:gift-surg/NiftyMIC.git`

Install all Python-dependencies by
* `pip install -r requirements.txt`

Set environment variables so that the NiftyMIC installer can build the necessary command line interfaces written in C++. Respective variables can be set using the prefix `NIFTYMIC_`. Typically, pointing to the installed [ITK_NiftyMIC][itkniftymic] directory is sufficient, i.e.
* `export NIFTYMIC_ITK_DIR=absolute-path-to-ITK_NiftyMIC-build`

Install NiftyMIC and its command line interfaces by running
* `pip install -e .`

Check installation via
* `python -m nose tests/installation_test.py`

Check optional [fetal_brain_seg][fetal_brain_seg] installation:
* add `export FETAL_BRAIN_SEG="absolute-path-to-fetal_brain_seg` to your `.bashrc` (or equivalent)
* run `python -m nose tests/installation_test_fetal_brain_seg.py`

### Installation Remarks
Installation of the command line tools (`install_cli.py` executed via `setup.py`) relies on [CMake][cmake] and [Boost][boost]. In case of having installed them in standard locations, the above instructions should work fine.

If the command line install fails you might need to set additional environment variables so that the underlying `cmake` compilation is successful. The respective variables can be set by exporting the respective variables using the prefix `NIFTYMIC_`.
For example, in case of Boost is not installed in a standard directory also run
* `export NIFTYMIC_BOOST_ROOT=path-to-Boost-root`

You can then test the installation running `python install_cli.py`. Once successful, run `pip install -e .` afterwards.

---
During the installation on our cluster a problem was encountered as an incorrect Boost path was returned after exporting `NIFTYMIC_ITK_DIR`only. Adding the flag `export NIFTYMIC_Boost_NO_BOOST_CMAKE=ON` did the [trick](https://stackoverflow.com/questions/9948375/cmake-find-package-succeeds-but-returns-wrong-path). 


### Code Documentation
Documentation for the Python source-files can be generated provided [Doxygen](http://www.doxygen.org) is installed. Within the root folder run
* `cd doc`
* `doxygen doxyfile`
* `open html/index.html`

[cmake]: https://cmake.org/
[boost]: http://www.boost.org/
[itkniftymic]: https://github.com/gift-surg/ITK_NiftyMIC/wikis/home
[simplereg-dependencies]: https://github.com/gift-surg/SimpleReg/wikis/simplereg-dependencies
[fetal_brain_seg]: https://github.com/gift-surg/fetal_brain_seg

