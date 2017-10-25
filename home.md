
# Installation
NiftyMIC builds on a couple of additional libraries whose installation requirements need to be met. The installation therefore comes in three steps

1. [Installation of NiftyMIC_ITK][niftymicitk-install]
1. [Installation of SimpleReg dependencies][simplereg-install]
1. [Installation of NiftyMIC][niftymic-install]

## Installation of (Wrap)ITK
The Volumetric MRI Reconstruction tool builds on ITK and relies on an extended version specifically developed for its use. By following the instructions [here][itkniftymic] an extended ITK package will be installed and made accessible to Python. This installation is certainly the most time-consuming process and may take a couple of hours to compile.

## Installation of additional Python Packages
Clone the Volumetric MRI Reconstruction Toolkit by
* `git clone git@cmiclab.cs.ucl.ac.uk:GIFT-Surg/NiftyMIC.git`

and run 
* `pip install -r requirements.txt`
* `pip install -e .`

in the parent directory which should install all required Python packages.

## Build ITK-cpp code
For certain motion correction applications you will need to compile the code in `src/cpp`. Being in the root directory, compile the source code by linking it with the built ITK and Boost libraries via
* `mkdir -p build/cpp/`
* `cd build/cpp/`
* `cmake -DITK_DIR=path-to-ITK_NiftyMIC-build -DBOOST_ROOT=path-to-Boost-root ../../niftymic/cli`
* `make -j`

On the cluster I encountered an issue with that compilation line. Adding `-DBoost_NO_BOOST_CMAKE=ON` did the [trick](https://stackoverflow.com/questions/9948375/cmake-find-package-succeeds-but-returns-wrong-path). 

Therefore, example lines for compilations read
* **Mac OS X Yosemite 10.10**:
  * `cmake -DITK_DIR="~/development/ITK/ITK_NiftyMIC-build" -DBOOST_ROOT="/opt/local/include" ../../niftymic/cli`
* **Ubuntu 14.04**:
  * `cmake -DITK_DIR="~/development/ITK/ITK_NiftyMIC-build" -DBOOST_ROOT="/usr/include" ../../niftymic/cli` 
* **Cluster 'wise'** :
  * `source /opt/rh/devtoolset-3/enable`
  * `cmake -DITK_DIR=~/development/ITK/ITK_NiftyMIC-build -DBoost_NO_BOOST_CMAKE=ON ../../niftymic/cli`


## Additional dependencies
Additional dependencies are
* [NiftyReg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg)
* [FSL tools](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/)
* [ITK-SNAP](http://www.itksnap.org/pmwiki/pmwiki.php)
* [Convert3D](http://www.itksnap.org/pmwiki/pmwiki.php?n=Convert3D.Convert3D)

ITK-SNAP is set as default for visualizing images. All packages need to be installed separately so that they are accessible from the command line, i.e. by using `reg_aladin`, `flirt`, `bet`, `itksnap` or `c3d_affine_tool`. 

Note, that FSL and Convert3D is used via [Nipype](https://media.readthedocs.org/pdf/nipype/latest/nipype.pdf). Nipype provides wrappers around many neuroimaging tools and contains some algorithms. These tools will
need to be installed for Nipype to run. You can create containers with different versions of these tools installed
using [Neurodocker](https://github.com/kaczmarj/neurodocker)

# Code Documentation
A documentation for the Python source-files can be generated in case [Doxygen](http://www.doxygen.org) is installed. Within the root folder `VolumetricReconstruction` run
* `cd doc/py`
* `doxygen doxyfile`
* `open html/index.html`

[niftymicitk-install]: https://cmiclab.cs.ucl.ac.uk/GIFT-Surg/ITK_NiftyMIC/wikis/home
[simplereg-install]: https://cmiclab.cs.ucl.ac.uk/GIFT-Surg/SimpleReg/wikis/simplereg-dependencies
[niftymic-install]: 
