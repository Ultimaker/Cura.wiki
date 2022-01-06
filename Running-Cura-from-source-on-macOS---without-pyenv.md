### Contents

0. [Alternative method](#alternative-method)
1. [Xcode & Command Line Tools](#xcode--command-line-tools)
2. [CMake & Command Line Tools](#cmake--command-line-tools)
3. [Homebrew](#homebrew)
4. [Python 3.8.10 & Virtual Environments](#python-3810--virtual-environments)
5. [Additional Libraries](#additional-libraries)
6. [SIP](#sip)
7. [Protobuf](#protobuf)
7. [Arcus](#arcus)
8. [Savitar](#savitar)
9. [Charon](#charon)
10. [pynest2d](#pynest2d)
11. [CuraEngine](#curaengine)
12. [Cura & Uranium](#cura--uranium)

### Notes
- These instructions are taking for granted that the user is using the latest versions of either macOS Catalina (10.15.7) or Big Sur (11.4). It has **not** been tested on earlier macOS releases (e.g., Mojave) or newer ones (e.g., Monterey).
- These instructions use `pyenv` to create a virtual environment for your Python projects. This can be very helpful for later reconfiguration and troubleshooting, but is not necessary if you do not wish to do it _(In this guide we will only cover using `pyenv`)_
- These instructions also use bracketed text in all-capitals to signify places where you should type your own information. For example, a path might be written as: `~/[USERNAME]` or `[PATH TO CURA REPO]` and should have the text (including brackets) be replaced.

## Alternative method

Before we begin this guide, we should mention that "officially", Cura is built as follows:
* The [cura-build-environment](https://github.com/Ultimaker/cura-build-environment) repository is cloned and all its projects (i.e., all Cura dependencies like Python, Qt, PyQt, sip, etc.) are built one by one following a CMake script.
* Once the dependencies are built the [cura-build](https://github.com/Ultimaker/cura-build) repository is cloned, so that Cura, CuraEngine, Uranium, libCharon, fdm_materials and cura-binary-data are installed.

As a result, at this point you can choose whether you would like to follow the "official" path with all the problems it might entail for each user/OS installation or you can continue with the following steps and install the dependencies manually. If you choose for the former option please refer to the respective repositories to view the actual steps you will need to take for installing each.


## Xcode & Command Line Tools

1. Go to the Mac App Store, search for "Xcode" and press "Get".
2. After installing, make sure to open Xcode at least once and accept the license agreement.
3. Open Terminal and run the following command to install the Xcode command line tools: 
    ```
    $ xcode-select --install
    ```
4. A window will prompt you to download and install, click "Install".

## CMake & Command Line Tools
1. Download the CMake macOS binary from the website. It can be found [here](https://cmake.org/download/).
2. Once the download is finished, open the `.dmg` archive and drag the application to your applications folder (`/Applications`).
3. Open the terminal and run the following command to install the CMake command line tools:
    ```
    $ sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install
    ```

## Homebrew
Homebrew is used to install software and libraries via the command line, similar to `apt-get` for Linux, and `npm` for Node.js/Javascript.
To install Homebrew, run the following command in Terminal:

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Python 3.8.10
1. First, create a development folder to copy all the dependencies, like `/Users/$USER/development/cura_installation`
2. Download the macOS installer for Python 3.8.10 from [here](https://www.python.org/ftp/python/3.8.10/python-3.8.10-macosx10.9.pkg). Python will then be installed as a framework in: `/Library/Frameworks/Python.framework/Versions/3.8/bin/python3.8`
3. Check if more recent versions of python had been installed on the system: run `python3 --version` on the terminal. If the output is `3.8.10` then all is fine. Otherwise, we can remove the existing symlink for `python3` and create a new one to point to our installation:
    ```
    $ sudo rm /usr/local/bin/python3
    $ sudo ln -s /Library/Frameworks/Python.framework/Versions/3.8/bin/python3.8 /usr/local/bin/python3
    ```
## Additional Libraries
We can then install the dependencies using `pip`:
    ```
    $ python3 -m pip install numpy scipy colorlog netifaces zeroconf pyserial PyQt5==5.15.2 requests shapely trimesh keyring cryptography sentry_sdk
    ```
    **Note:** We specify PyQt5's version 5.15.2 as the current version.


## SIP
1. Download SIP 4.19.25 from [here](https://www.riverbankcomputing.com/static/Downloads/sip/4.19.25/sip-4.19.25.tar.gz).
2. Extract the archive and then copy its contents to the <cura_installation> development folder 
3. In the Terminal, navigate to the extracted folder:
    ```
    $ cd <cura_installation>/sip-4.19.25
    ```
4. Next, we will install SIP by running the following commands:
    ```
    $ python3 configure.py
    $ make
    $ make install
    ```

## Protobuf
1. Download `protobuf` from [here](https://github.com/protocolbuffers/protobuf/archive/refs/tags/v3.15.7.tar.gz).
2. Extract the archive and then copy its contents to the <cura_installation> development folder 
3. In the Terminal, navigate to the extracted folder:
    ```
    $ cd <cura_installation>/protobuf-3.15.7
    ```
4. Create the installation and build directories:
    ```
    $ mkdir install_dir
    $ mkdir cmake_build && cd cmake_build
    ```
5. Configure and build `protobuf` using the following commands:
    ```
    $ cmake -DCMAKE_INSTALL_PREFIX=../install_dir -DCMAKE_INSTALL_LIBDIR=lib -Dprotobuf_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=Release -G "Unix Makefiles" ../cmake
    $ make -j4
    $ make install
    ```

## Arcus
1. Clone the `libArcus` repository inside the <cura_installation> folder:
    ```
    $ git clone https://github.com/Ultimaker/libArcus.git
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd libArcus
    $ mkdir build && cd build
    ```
3. Set variables for the `protobuf` source and install paths:
    ```
    $ PROTOBUF_SRC=<cura_installation>/protobuf-3.15.7
    $ PROTOBUF_INSTALL=<cura_installation>/protobuf-3.15.7/install_dir
    ```
4. Configure and build `libArcus` using the following commands: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 -DSIP_INCLUDE_DIRS=/Library/Frameworks/Python.framework/Versions/3.8/include/python3.8 -DBUILD_STATIC=ON -DBUILD_PYTHON=ON -DBUILD_EXAMPLES=OFF -DPROTOBUF_SRC_ROOT_FOLDER=$PROTOBUF_SRC -DPROTOBUF_LIBRARY=$PROTOBUF_INSTALL/lib/libprotobuf.a -DPROTOBUF_INCLUDE_DIR=$PROTOBUF_INSTALL/include -DPROTOBUF_PROTOC_EXECUTABLE=$PROTOBUF_INSTALL/bin/protoc ..
    $ make -j4
    $ make install
    ```

## Savitar
1. clone the `libSavitar` repository inside the <cura_installation> folder:
    ```
    $ git clone https://github.com/Ultimaker/libSavitar.git
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd libSavitar
    $ mkdir build && cd build
    ```
3. Configure and build `libSavitar` using the following commands: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 -DSIP_INCLUDE_DIRS=/Library/Frameworks/Python.framework/Versions/3.8/include/python3.8 -DBUILD_STATIC=ON -DBUILD_PYTHON=ON ..
    $ make -j4
    $ make install
    ```

## Charon
1. clone the `libCharon` repository inside the <cura_installation> folder:
    ```
    $ git clone https://github.com/Ultimaker/libCharon.git
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd libCharon
    $ mkdir build && cd build
    ```
3. Configure and build `libCharon` using the following commands: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 -DPython3_EXECUTABLE=/Library/Frameworks/Python.framework/Versions/3.8/bin/python3 ..
    $ make -j4
    $ python3 -m pip install ..
    ```

## pynest2d and its dependencies
In order to build `pynest2d`, we first need to install `nlopt`, `clipper`, the `Boost` headers and the `libnest2d` library.
1. nlopt can easily be installed via homebrew using the below command:
    ```
    brew install nlopt
    ```
2. Clipper cannot be installed via homebrew on macOS, so we have to download it and build it ourselves. The library can be downloaded from:
https://sourceforge.net/projects/polyclipping/files/clipper_ver6.4.2.zip
3. Extract the archive, copy its contents in the <cura_installation> folder and navigate to it:
    ```
    $ cd <cura_installation>/clipper_ver6.4.2/cpp
    ```
4. Create a build directory and switch to it:
    ```
    $ mkdir build && cd build
    ```
5. Install this library to your environment.
    ```
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_CXX_FLAGS=-fPIC -DBUILD_SHARED_LIBS=OFF ..
    make
    make install
    ```
6. Set the `$CLIPPER_PATH` environment variable:
    ```
    $ export CLIPPER_PATH=/Library/Frameworks/Python.framework/Versions/3.8
    ```
7. Download the Boost headers from [here](http://sourceforge.net/projects/boost/files/boost/1.67.0/boost_1_67_0.tar.bz2)
8. Extract the archive, copy its contents in the <cura_installation> folder and navigate to it:
    ```
    cd <cura_installation>/boost_1_67_0
    ```
9. Copy the headers to your virtual environment:
    ```
    cp -r boost/ /Library/Frameworks/Python.framework/Versions/3.8/include/boost
    ```
10. Clone the `libnest2d` repository within the <cura_installations> folder:
    ```
    $ git clone https://github.com/Ultimaker/libnest2d.git
    ```
11. Go to the repository's directory, create a build directory and switch to it.
    ```
    cd libnest2d
    mkdir build && cd build
    ```
12. Install this library to your environment.
    ```
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 ..
    make install
    ```
13. Clone the `pynest2d` repository within the <cura_installations> folder:
    ```
    $ git clone https://github.com/Ultimaker/pynest2d.git
    ```
14. Go to the repository's directory, create a build directory and switch to it.
    ```
    $ cd pynest2d
    $ mkdir build && cd build
    ```
15. Configure and build `pynest2d` using the following commands:
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 -DSIP_INCLUDE_DIRS=/Library/Frameworks/Python.framework/Versions/3.8/include/python3.8 ..
    $ make -j4
    $ make install
    ```

## CuraEngine
1. Clone the `CuraEngine` repository within the <cura_installations> folder:
    ```
    $ git clone https://github.com/Ultimaker/CuraEngine.git
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd CuraEngine
    $ mkdir build && cd build
    ```
3. Configure and build `CuraEngine` using the following commands: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/Library/Frameworks/Python.framework/Versions/3.8 -DCMAKE_PREFIX_PATH=/Library/Frameworks/Python.framework/Versions/3.8 -DProtobuf_LIBRARY_RELEASE=$PROTOBUF_INSTALL/lib/libprotobuf.a -DProtobuf_INCLUDE_DIR=$PROTOBUF_INSTALL/include -DProtobuf_PROTOC_EXECUTABLE=$PROTOBUF_INSTALL/bin/protoc -DPROTOC=$PROTOBUF_INSTALL/bin/protoc -DArcus_DIR=/Library/Frameworks/Python.framework/Versions/3.8/lib/cmake/Arcus ..
    $ make -j4
    $ make install
    ```

## Cura & Uranium
1. Clone the `Cura`, `Uranium`, `fdm_materials` and `cura-binary-data` repositories within the <cura_installation> folder:
    ```
    $ git clone https://github.com/Ultimaker/Cura.git
    $ git clone https://github.com/Ultimaker/Uranium.git
    $ git clone https://github.com/Ultimaker/fdm_materials.git
    $ git clone https://github.com/Ultimaker/cura-binary-data.git
    ```
2. Go to the repository directory:
    ```
    $ cd Cura
    ```
3. Link `CuraEngine` to Cura by running the following command:
    ```
    $ ln -s /Library/Frameworks/Python.framework/Versions/3.8/bin/CuraEngine .
    ```
4. Link the `fdm_materials` to Cura by running the following command:
    ```
    $ ln -s <cura_installation>/fdm_materials ./resources/materials
    ```
5. Add Uranium to the Python path by running the following command:
    ```
    $ export PYTHONPATH=<cura_installation>/Uranium:${PYTHONPATH}
    ```
6. Copy the What's New images and texts to Cura by running the following command:
   ```
   $ cp -r <cura_installation>/cura-binary-data/cura/resources/texts/* ./resources/texts/
   $ cp -r <cura_installation>/cura-binary-data/cura/resources/images/* ./resources/images/
   ```
6. Run Cura with the following command:
    ```
    $ python3 cura_app.py
    ```