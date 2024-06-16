## Windows

Building on Windows is tested with the Visual Studio 2022 MSVC compiler (choose the C++ workflow when installing). You will need to install git. Optionally you may want to use VSCode with the CMake Tools extension to build. To build from the Visual Studio x64 Command Prompt:

```
mkdir build
cd build
cmake .. -G"Visual Studio 17 2022" -Ax64
cmake --build . --config Release --target install
```

The install target will also package a zip file with all required content. This is done by an install step using a powershell script.

## Windows with WSL 2

The Windows Subsystem for Linux version 2 supports GUI applications right out of the box. This allows you to easily build and debug both Windows and Linux builds straight from VSCode with the CMake extension. The only wrinkle is that by default you will be logged-in as root from VSCode/CMakeTools, which doesn't support GUI apps. We will fix that. Also note there is no need to partition your drive -- you can use the same location you cloned the repo to since WSL2 has access to your Windows drives.

Prerequisites:
* Install WSL2 in windows. If already installed you may need to update to latest. In a PowerShell windows (run as Administrator) type `wsl --install`. If you are updating type `wsl --update`. Next restart WSL2 by typing `wsl --shutdown`.




## ubuntu

Building for Ubuntu is tested with Clang 13 and GCC 11.2 (and is known to work with more recent releases). CMake and Git are required. Ninja is suggested but optional. The 'Software and Updates' app allows you to manage (add and remove) repositories or use the command line:
```
sudo apt-get install gdebi               # Installs gdebi to allow command-line deb file installation. Optional.
sudo apt-get install git                 # Install git or download the source as a zip.
sudo gdebi Downloads/smartgit-19_1_7.deb # Install smartgit or some other git frontend. Optional.
sudo apt-get install llvm                # The compiler. Optional if not using GCC.
sudo apt-get install clang               # The compiler. Optional if not using GCC.
sudo apt-get install lldb                # The debugger. Optional if not using GCC.
sudo apt-get install cmake               # CMake.
sudo apt-get install ninja-build         # Ninja build system.
sudo update-alternatives --config c++    # Choose clang. Optional if not using GCC.
sudo update-alternatives --config cc     # Choose clang. Optional if not using GCC.
```

I usually use VSCode with the CMake Tools to build. Alternatively from the command line:
```
mkdir ninjabuild
cd ninjabuild
cmake .. -GNinja
ninja install
```
You can pass -DCMAKE_BUILD_TYPE=Debug (or Release) to cmake if so desired. The install target places the viewer into a ViewerInstall directory along with any data resources it needs. Install is also leveraged to build packages. If you configure and build with:
```
cmake .. -GNinja -DPACKAGE_DEB=True
ninja install
```

Then a deb file with all required content will be generated.
