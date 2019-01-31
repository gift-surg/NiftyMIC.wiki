# Pre-configured NiftyMIC as Virtual Machine
NiftyMIC can also be used using a pre-configured virtual machine via [VirtualBox][virtualbox]. 

### Installation
The prepared virtual machine builds on Ubuntu 18.04 (Lubuntu) and can be downloaded from [here][niftymic_vm]. After installation of VirtualBox and its Extension Pack, import the virtual machine via 'File -> Import Appliance ...' and follow the instructions.

The login details for the provided virtual machine are:
* User: `NiftyMIC`
* Password: `NiftyMIC123`

To update to the latest version of NiftyMIC, open the terminal (`Ctrl+Alt+T`) and run
* `cd Software/NiftyMIC`
* `pip uninstall niftymic`
* `git pull origin master --tags`
* `pip install -e .`

### VirtualBox Host Folder Access
In order to access the host folder on your local machine, update the sharing details in 'Settings -> Shared Folders'. The shared host folder should then be visible as 'sf_vboxshare' on the Desktop. More information can be found, e.g., [here][host_folder].

[niftymic_vm]: https://www.dropbox.com/s/d1xx4czewivgxhs/Lubuntu%2018.04.ova?dl=0
[virtualbox]: https://www.virtualbox.org/
[host_folder]: https://websiteforstudents.com/access-virtualbox-host-folders-from-ubuntu-17-10-guest-machines/