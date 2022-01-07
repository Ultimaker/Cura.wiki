### Contents

1. [Introduction](#introduction)
2. [Cura-build CMake Workflow](#cura-build-cmake-workflow)
3. [Additional Dependencies](#additional-dependencies)
4. [SIP](#sip)
5. [protobuf](#protobuf)
6. [Arcus](#arcus)
7. [Savitar](#savitar)
8. [Charon](#charon)
9. [pynest2d](#pynest2d)
9. [CuraEngine](#curaengine)
10. [Cura, Uranium & Materials](#cura-uranium--materials)

### Notes
- These instructions are a work in progress and will be updated in the future.
- These instructions use bracketed text in all-capitals to signify places where you should type your own information. For example, a path might be written as: `/home/[USERNAME]/` or `[PATH TO CURA REPO]` and should have the text (including brackets) be replaced.

## Introduction
There are two ways in which you could set up a development environment: Using the individual repositories and linking those together, or by running a CMake script that tries to find all dependencies automatically. Both have advantages and disadvantages. Generally the CMake workflow is more automatic but more error-prone as well, while the alternative requires some more manual typing in the terminal.

## Alternative: Cura-build CMake workflow
You can make a choice: There is a simplified workflow available to download and build all of Cura's dependencies based on a CMake script. To do this, execute the following steps:
1. Clone the [cura-build-environment](https://github.com/Ultimaker/cura-build-environment) repository.
2. Create a `build` subdirectory in that repository.
3. Open CMake and point its source directory to your `cura-build-environment` repository and the build directory to the `build` subdirectory.
4. Configure and generate. Use the GCC make files to compile these.
5. Open a terminal and run `make` in the build directory. If all goes well, this should build all dependencies.
6. Run `make install` to install the dependencies.
7. Clone the [cura-build](https://github.com/Ultimaker/cura-build) repository.
8. Create a `build` subdirectory in that repository.
9. Open CMake and point its source directory to your `cura-build` repository and the build directory to the `build` subdirectory.
10. Configure and generate. Use the GCC make files to compile these.
11. Open a terminal and run `make` in the build directory. If all goes well, this should build Cura's main components.
12. Find your source folders in the `-prefix` subdirectories of the `build` directory.

If this workflow doesn't work out for you, you can proceed below by installing the dependencies manually.

## Additional Dependencies
Before installing the main Cura dependencies, we must first install a few additional dependencies.

1. To install, run the following commands in the Terminal:
    ```
    sudo apt-get install git cmake zlib1g-dev libssl-dev libboost-dev libclipper-dev libnlopt-dev libnlopt-cxx-dev libxcb-xinerama0
    sudo apt-get install python3-scipy python3-pip
    sudo pip3 install pyserial PyQt5==5.15 shapely zeroconf trimesh sentry-sdk
    ```
    **Note:** We specify PyQt5's version as 5.15 as the current version.

## SIP
0. Remove the SIP package that might be in your python environment:
    ```
    $ pip3 uninstall sip
    ```
Make sure this step completes successfully: either nothing has to be done because sip isn't installed, or the uninstall completed successfully. You may need `sudo pip3 uninstall sip` in case you run into permission problems.
1. Download SIP 4.19.2+ [here](https://www.riverbankcomputing.com/software/sip/download) or [here](https://pypi.python.org/pypi/SIP/4.19#downloads).
2. Extract the archive.
3. In the Terminal, navigate to the extracted folder:
    ```
    $ cd [SIP PATH]
    ```
4. Next, we will install SIP by running the following commands:
    ```
    $ python3 configure.py
    $ make
    $ sudo make install
    ```

## protobuf
1. Clone the `protobuf` repository to a directory of your choosing (replace `[PROTOBUF PATH]`). On Ubuntu, suggested location for user programs is in /usr/lib/, i.e. /usr/lib/protobuf/.  :
    ```
    $ mkdir [PROTOBUF PATH]
    $ git clone https://github.com/google/protobuf.git [PROTOBUF PATH]
    ```
    **Note:** This step assumes you have Git installed. If not, download and install it from [here](https://git-scm.com/download/mac).
2. After you've cloned the repository, make sure you switch to a branch using at least version 3.5.0:
    ```
    $ git checkout 3.5.x
    ```
3. Create a build directory and switch to it :
    ```
    $ mkdir build && cd build
    $ cmake ../cmake -Dprotobuf_BUILD_TESTS=OFF -DCMAKE_CXX_FLAGS=-fPIC
    ```
OR
    ```
    $ cmake --build ../cmake --target ./
    ```

OR
    Install cmake-gui .

4. In the newly created `CMakeCache.txt` file, make sure the `CMAKE_CXX_FLAGS:FLAGS` property is set to `-fPIC`.
5. Build `protobuf`:
    ```
    $ make
    $ sudo make install
    ```

## Arcus
1. Clone the `libArcus` repository to a directory of your choosing (replace `[LIBARCUS PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/libArcus.git [LIBARCUS PATH]
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd [LIBARCUS PATH]
    $ mkdir build && cd build
    ```
3. Configure and build `libArcus` using the following commands:  
    ```
    $ cmake ..
    $ make -j4
    $ sudo make install
    ```
**Note:** if you are using virtual environments make sure to replace `[WORKSPACE]` with the path where your `pyenv` virtual environments are, and `[VIRTUALENV]` with the current virtual environment.

4. Make sure you link Arcus to the Python 3.6 (or higher) directory by running:
    ```
    $ sudo ln -s /usr/local/lib/python3/dist-packages/Arcus.so /usr/local/lib/python3.6/dist-packages/Arcus.so
    ```
**Note: ** If you are using a higher Python version, the second part of the last command needs to be updated to reflect that. 

## Savitar
1. clone the `libSavitar` repository to a directory of your choosing (replace `[LIBSAVITAR PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/libSavitar.git [LIBSAVITAR PATH]
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd [LIBSAVITAR PATH]
    $ mkdir build && cd build
    ```
3. Configure and build `libSavitar` using the following commands: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DBUILD_STATIC=ON -DBUILD_PYTHON=ON -DBUILD_EXAMPLES=OFF ..
    $ make -j4
    $ sudo make install
    ```

## Charon
1. Clone the `libCharon` repository to a directory of your choosing (replace `[LIBCHARON PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/libCharon.git [LIBCHARON PATH]
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd [LIBCHARON PATH]
    $ mkdir build && cd build
    ```
3. Configure and build `libCharon` using the following commands. We'll use pip3 to install the library to prevent file ownership problems associated with a `sudo make install`: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV ..
    $ make -j4
    $ pip3 install ..
    ```

## pynest2d
1. Install the dependencies of pynest2d on your system:
    ```
    $ sudo apt install libboost-dev libnlopt-dev libnlopt-cxx-dev libpolyclipping-dev
    ```
2. Clone the `libnest2d` repository to a directory of your choosing (replace `[LIBNEST2D PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/libnest2d.git [LIBNEST2D PATH]
    ```
3. Go to the repository's directory, create a build directory and switch to it.
    ```
    cd [LIBNEST2D PATH]
    mkdir build && cd build
    ```
4. Install this library to your environment.
    ```
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV ..
    sudo make install
    ```
5. Clone the `pynest2d` repository to a directory of your choosing (replace `[PYNEST2D PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/pynest2d.git [PYNEST2D PATH]
    ```
6. Go to the repository's directory, create a build directory and switch to it.
    ```
    $ cd [PYNEST2D PATH]
    $ mkdir build && cd build
    ```
7. Configure and build `pynest2d` using the following commands:
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DBUILD_STATIC=ON ..
    $ make -j4
    $ sudo make install
    ```

## CuraEngine
1. Clone the `CuraEngine` repository to a directory of your choosing (replace `[CURAENGINE PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/CuraEngine.git [CURAENGINE PATH]
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd [CURAENGINE PATH]
    $ mkdir build && cd build
    ```
3. Configure and build `CuraEngine` using the following commands: 
    ```
    $ cmake ..
    $ make -j4
    $ sudo make install
    ```

## Cura, Uranium & Materials
1. Clone the `Cura`, `Uranium`, and `fdm_materials` repositories to directories of your choosing (replace `[CURA PATH]`, `[URANIUM PATH]`, and `[FDM_MATERIALS PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/Cura.git [CURA PATH]
    $ git clone https://github.com/Ultimaker/Uranium.git [URANIUM PATH]
    $ git clone https://github.com/Ultimaker/fdm_materials.git [FDM_MATERIALS PATH]
    ```
2. Go to the repository directory:
    ```
    $ cd [CURA PATH]
    ```
3. Link `CuraEngine` to Cura by running the following command:
    ```
    $ ln -s /usr/local/bin/CuraEngine .
    ```
4. Link the `fdm_materials` to Cura by running the following command:
    ```
    $ mkdir resources/materials
    $ ln -s [FDM_MATERIALS PATH] resources/materials/fdm_materials
    ```
5. Add Uranium to the Python path by running the following command:
    ```
    $ export PYTHONPATH=[URANIUM_PATH]:${PYTHONPATH}
    ```
6. Run Cura with the following command:
    ```
    $ python3 cura_app.py
    ```