### Contents

1. [Additional Dependencies](#additional-dependencies)
2. [SIP](#sip)
3. [protobuf](#protobuf)
4. [Arcus](#arcus)
5. [Savitar](#savitar)
6. [Charon](#charon)
7. [CuraEngine](#curaengine)
8. [Cura & Uranium](#cura--uranium)

### Notes
- These instructions are a work in progress and will be updated in the future.
- These instructions use bracketed text in all-capitals to signify places where you should type your own information. For example, a path might be written as: `~/[USERNAME]` or `[PATH TO CURA REPO]` and should have the text (including brackets) be replaced.

## Additional Dependencies
Before installing the main Cura dependencies, we must first install a few additional dependencies.

1. To install, run the following commands in the Terminal:
    ```
    sudo apt-get install git
    sudo apt-get install cmake zlib1g-dev libssl1.0-dev
    sudo apt-get install python3-scipy python3-pip
    sudo pip3 install pyserial PyQt5==5.10 shapely zeroconf trimesh
    ```
    **Note:** We specify PyQt5's version as 5.10 as the current version.

## SIP
0. Remove the SIP package that might be in your python environment:
    ```
    $ pip3 uninstall sip
    ```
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
3. Go to the repository directory, and create a build directory and switch to it (there is already a `build` directory so we call ours `build-dir`):
    ```
    $ cd [PROTOBUF PATH]
    $ mkdir build-dir && cd build-dir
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

4. Make sure you link Arcus to the Python 3.6 directory by running:
    ```
    $ sudo ln -s /usr/local/lib/python3/dist-packages/Arcus.so /usr/local/lib/python3.6/dist-packages/Arcus.so
    ```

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
1. clone the `libCharon` repository to a directory of your choosing (replace `[LIBCHARON PATH]`):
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

## Cura & Uranium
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