Welcome to the Tacit Viewer wiki.


# Setting Up Ubuntu
* sudo apt-get update
* sudo apt-get install gdebi                # Installs this gdebi thing that adds support for installing deb files.
* sudo apt-get install git
* sudo gdebi Downloads/smartgit-19_1_7.deb  # Installs smartgit, my favourite git frontend at the moment.
* sudo apt-get install llvm                 # The compiler.
* sudo apt-get install clang                # The compiler.
* sudo apt-get install lldb                 # The debugger.
* sudo apt-get install codelite             # The IDE.

Useful repositories. Can be installed in the Gui from the Ubuntu Software and Updates App.
* https://repos.codelite.org/ubuntu3/ eoan universe    # For latest codelite

The Software and Updates app allows you to manage (and disable) repositories.
* sudo add-apt-repository ppa:eugenesan/ppa # Adds a repo
* sudo add-apt-repository --remove ppa:eugenesan/ppa # Removes a repo

To use WSL and allow it to create a deb file:
* sudo update-alternatives --set fakeroot /usr/bin/fakeroot-tcp
