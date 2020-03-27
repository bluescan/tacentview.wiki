Welcome to the Tacit Viewer wiki.

# In Progress
* Current resize options are only available from the save dialogs. Considering a separate resize dialog (with lock aspect toggle).
* Images currently get 'unloaded' to save memory (LRU) when total memory use hits a max. Need to consider how this interacts with unsaved but edited (dirty) images. This is now 'mostly' done and fixed.
* Direction keys in cropping mode to move selected edge/corner around one pixel at a time.
* Modify next and prev power-of-2 buttons to just show the value.

# Future Possibilities
* Support for more dds pixel formats (floating-point).
* Modify image cropping to allow panning at high magnifications.
* Considering getting going on Linux/Ubuntu using CodeLite IDE. So far setup has involved these commands:

# Setting up Ubuntu
* sudo apt-get update
* sudo apt-get install gdebi                # Installs this gdebi thing that adds support for installing deb files.
* sudo apt-get install git
* sudo gdebi Downloads/smartgit-19_1_7.deb  # Installs smartgit, my favourite git frontend at the moment.
* sudo apt-get install llvm                 # The compiler.
* sudo apt-get install clang                # The compiler.
* sudo apt-get install lldb                 # The debugger.
* sudo apt-get install codelite             # The IDE.

The Software and Updates app allows you to manage (and disable) repositories.
* sudo add-apt-repository ppa:eugenesan/ppa # Adds a repo
* sudo add-apt-repository --remove ppa:eugenesan/ppa # Removes a repo

Useful repositories. Can be installed in the Gui from the Ubuntu Software and Updates App.
* https://repos.codelite.org/ubuntu3/ eoan universe    # For latest codelite
