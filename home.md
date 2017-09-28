
# Installation

## Installation of (Wrap)ITK
The Volumetric MRI Reconstruction tool builds on ITK and relies on an extended version specifically developed for the Volumetric MRI Reconstruction toolkit. By following the instructions [here](https://cmiclab.cs.ucl.ac.uk/mebner/ITK/wikis/home) an extended ITK package will be installed and made accessible to Python. This installation is certainly the most time-consuming process and may take a couple of hours to compile.

## Installation of additional Python Packages
Clone the Volumetric MRI Reconstruction Toolkit by
* `git clone git@cmiclab.cs.ucl.ac.uk:mebner/VolumetricReconstruction.git`

and run 
* `pip install -r requirements.txt`
* `pip install -e .`

in the parent directory which should install all required Python packages.

## Build ITK-cpp code
For certain motion correction applications you will need to compile the code in `src/cpp`. Being in the root directory, compile the source code by linking it with the built ITK and Boost libraries via
* `mkdir -p build/cpp/`
* `cd build/cpp/`
* `cmake -D ITK_DIR=path-to-ITK-build_dev -D BOOST_ROOT=path-to-Boost-root ../../src/cpp/`
* `make -j`

On the cluster I encountered an issue with that compilation line. Adding `-DBoost_NO_BOOST_CMAKE=ON` did the [trick](https://stackoverflow.com/questions/9948375/cmake-find-package-succeeds-but-returns-wrong-path). 

Therefore, example lines for compilations read
* `cmake -D ITK_DIR="~/development/ITK/ITK-build_dev" -D BOOST_ROOT="/opt/local/include" ../../src/cpp` (Mac OS X Yosemite 10.10)
* `cmake -D ITK_DIR="~/development/ITK/ITK-build_dev" -D BOOST_ROOT="/usr/include" ../../src/cpp` (Ubuntu 14.04)
* `/share/apps/cmake-3.6.2/bin/cmake -D ITK_DIR=~/development/ITK/ITK-build_dev -DBoost_NO_BOOST_CMAKE=ON ../../src/cpp/evelopment/ITK/ITK-build_dev -DBoost_NO_BOOST_CMAKE=ON ../../src/cpp` (Cluster 'wise')


### NiftyReg
The class `NiftyReg` provides a basic wrapper for [NiftyReg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg) and makes both `reg_aladin` and `reg_f3d` accessible to Python. Installation instructions for NiftyReg can be found on the website.

### Brain Extraction Tool (BET)


### Visualization
The Volumetric MRI Reconstruction Toolkit uses [ITK-SNAP](http://www.itksnap.org/pmwiki/pmwiki.php) for the visualization of images. In case you want to make use of it, make sure ITK-SNAP is installed and can be accessed via `itksnap` from the command line.


# Code Documentation
A documentation for the Python source-files can be generated in case [Doxygen](http://www.doxygen.org) is installed. Within the root folder `VolumetricReconstruction` run
* `cd doc/py`
* `doxygen doxyfile`
* `open html/index.html`