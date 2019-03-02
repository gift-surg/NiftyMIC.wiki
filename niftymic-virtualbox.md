# Pre-configured NiftyMIC as Virtual Machine
NiftyMIC can also be used using a pre-configured virtual machine via [VirtualBox][virtualbox]. 
The prepared virtual machine builds on Ubuntu 18.04 and can be downloaded from [here][niftymic_vm].

### VirtualBox Set-up
1. Installation of [VirtualBox and its Extension Pack][viftualbox-downloads].
1. Import downloaded virtual machine (Ubuntu1804.ova) via 'File -> Import Appliance ...' and follow the instructions.
1. Set up the shared folder access via 'Settings -> Shared Folders' and replace '/home/mebner/' in *Folder Path* by the home directory of your host operating system, i.e. '/home/username/' on Linux or '/Users/username/' on Mac. Leave 'vboxshare' as the *Folder Name* for the shared folder. After set-up you will be able to access the files of your host operating system within your virtual machine at `/media/vboxshare/`.

### Login Credentials
After the VirtualBox set-up, you can start the vitual machine and log in by using the following details:
* User: `NiftyMIC`
* Password: `NiftyMIC123`

### Update to the latest NiftyMIC version
NiftyMIC (and [fetal_brain_seg][fetal_brain_seg]) is already pre-installed in the virtual machine.
To update to the latest version of NiftyMIC, open the terminal (`Ctrl+Alt+T`) and run
* `cd Software/NiftyMIC`
* `pip uninstall niftymic -y`
* `git pull origin master --tags`
* `pip install -e .`

After the update, open a new terminal for the changes to take effect.

### Use of NiftyMIC
Some examples of how to use NiftyMIC are provided on the [NiftyMIC][niftymic-usage] page.

[niftymic_vm]: https://www.dropbox.com/s/n9o7agmdvjrndop/Ubuntu1804.ova?dl=0
[virtualbox]: https://www.virtualbox.org/
[niftymic-usage]: https://github.com/gift-surg/NiftyMIC#usage
[fetal_brain_seg]: https://github.com/gift-surg/fetal_brain_seg
[viftualbox-downloads]: https://www.virtualbox.org/wiki/Downloads
[host_folder]: https://websiteforstudents.com/access-virtualbox-host-folders-from-ubuntu-17-10-guest-machines/