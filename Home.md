Welcome to the Tacent View wiki.

# Roadmap
* Copy/paste images from clipboard. **DONE**
* Command-line operations for image processing so TacentView can be integrated into build pipelines.
* Compression of BC and ASTC formats so ktx, ktx2, astc, and dds files can be written, not just read.
* Extract single or all frames from any multi-frame image. 

# Packaging zip for windows
* Open in vscode. Configure for Release. Build the Install target.
* Command line

# Packaging deb file for Ubuntu/Debian etc
* mkdir builddeb
* cd builddeb
* cmake .. -GNinja -DPACKAGE_DEB=True
* ninja install

# Creating a snap and uploading to store
* cd Linux/snapcraft
* snapcraft clean tacentview    // without tacentview an entire VM image is DLed.
* snapcraft
* sudo snap install --dangerous tacentview.snap    // To Test.
* sudo snap remove tacentview // To remove above.

* snapcraft export-login snapcraftcreds
* export SNAPCRAFT_STORE_CREDENTIALS=$(cat snapcraftcreds)
* snapcraft login
* snapscraft upload --release=edge tacentview_1.0.29_amd64.snap

Then manage it from the snap store.

# Setting Up Ubuntu
* sudo apt-get update
* sudo snap install snapcraft --classic
* sudo snap install multipass
* sudo apt-get install gdebi                # OPTIONAL Installs this gdebi thing that adds support for installing deb files.
* sudo apt-get install git
* sudo gdebi Downloads/smartgit-19_1_7.deb  # Installs smartgit, my favourite git frontend at the moment.
* sudo apt-get install llvm                 # The compiler.
* sudo apt-get install clang                # The compiler.
* sudo apt-get install lldb                 # The debugger.
* sudo update-alternatives --config cc      # Choose gcc or clang as default C compiler.
* sudo update-alternatives --config c++     # Choose gnu or clang as default C++ compiler.

The Software and Updates app allows you to manage (and disable) repositories.
* sudo add-apt-repository ppa:eugenesan/ppa # Adds a repo
* sudo add-apt-repository --remove ppa:eugenesan/ppa # Removes a repo

To use WSL and allow it to create a deb file:
* sudo update-alternatives --set fakeroot /usr/bin/fakeroot-tcp

# Design Notes on Commandline Options
A few notes on how the commanline options will be organized. In short there will be an arbitrary number on input files, a set of operations that get applied to the inputs (in a particular order), followed saving the output files(s). There is not necessarily a one-to-one mapping between input files and output files. For example, generating a contact-sheet would have many inputs, but only one output. Conversely, extracting frames from an image would have one input file, and many outputs. The input files are specified explicitly, the output files are implicit with options to control the naming and format.

By default, if there are no operations, the viewer opens the first file/directory in the GUI. Here's an example of specifying input files. The order may or may not be important. For example, when generating a contact sheet order is important.

`viewer.exe @filelist.txt landscape.jpg building.png`

Operations are specified using the operation option: --op (-o) followed by one of the following operations:
* quantize
* resizeimage
* resizecanvas
* extract
* flipbook
* combine
* levels
* contrast
* brightness
* crop
* flip
* rotate
* multalpha

These options get specified after --op. One per --op. Order is important. The parameters for each operation have defaults that may be modifies with other command-line options. Here's an example of specifying a colour quantize followed by a rotation.

`viewer.exe landscape.jpg --op quantize --op rotate`


