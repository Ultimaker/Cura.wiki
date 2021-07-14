### Contents

0. [Alternative method](#alternative-method)
1. [Xcode & Command Line Tools](#xcode--command-line-tools)
2. [CMake & Command Line Tools](#cmake--command-line-tools)
3. [Homebrew](#homebrew)
4. [Python 3.8.10 & Virtual Environments](#python-3810--virtual-environments)
5. [Additional Libraries](#additional-libraries)
6. [SIP](#sip)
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

## Python 3.8.10 & Virtual Environments
`pyenv` is used to install, remove, and switch between different versions of Python. This is very useful for the macOS development set-up because by default macOS comes with and uses Python 2.7 which is now legacy and a 3.X (3.9.4 at the time of writing) which is the system python. However, we will be installing and using Python 3.8.10, since it is the exact python version used in the official Cura builds. We will also install two more packages to facilitate the sandboxing of the dependencies.

1. To install pyenv, run the following command in Terminal:
    ```
    $ brew install pyenv pyenv-virtualenv pyenv-virtualenvwrapper
    ```
2. Before using it, though, we must enable it by adding a few lines to our bash profile. To edit `~/.bash_profile`, run the following command in Terminal:
    ```
    $ nano ~/.bash_profile
    ```
3. Add the following lines to the file (replace `[USERNAME]` with your user account name, and `[WORKSPACE]` with where you'd like to store your virtual environments):
    ```
    export PYENV_ROOT="/Users/[USERNAME]/.pyenv"
    export PATH="${PYENV_ROOT}/bin:${PATH}"
    export PATH="/Applications/CMake.app/Contents/bin":"${PATH}"
    export PYENV_VIRTUALENVWRAPPER_PREFER_PYVENV="true"
    source "/usr/bin/virtualenvwrapper.sh"
    export WORKON_HOME="/Users/[USERNAME]/[WORKSPACE]"
    eval "$(pyenv init -)"
    pyenv virtualenvwrapper
    ```
4. Press `Ctrl + O` to write the changes to the file, then `Return` to verify and finally `Ctrl + X` to close the editor.
5. To ensure it has installed correctly, open a new Terminal window and run the following command:
    ```
    $ pyenv
    ```
    You should see an output with the pyenv version, and usage commands.
6. Although macOS includes Python, it uses version 2.7 which is getting quite old, plus it is highly likely that after installing and updating Homebrew a newer system python has been installed (v3.9.4 at the time of writing). However, since Cura uses Python 3.8.10 in its official builds, we will install that version and force macOS to use it using `pyenv`. As a last note, we will also need to enable python to be installed as a framework, so that `libpython3.8.dylib` is also installed. If we don't do that, some of the dependencies we will install later on will use the system `libpython` and that might introduce weird behavior. So, to install Python 3.8.10, run the following command in the Terminal:
    ```
    $ PYTHON_CONFIGURE_OPTS="--enable-framework" pyenv install 3.8.10
    ```
    If you now run...
    ```
    $ pyenv global
    ```
    ...you will see that the `system` version is still the default global version.
7. To set 3.8.10 as our default global, run the following command:
    ```
    $ pyenv global 3.8.10
    ```
    If you now run...
    ```
    $ pyenv global
    ```
    ...you will see that the global version is now set to 3.8.10.
8. We will now create a virtual workspace for working on Cura. Give it a descriptive name:
    ```
    $ mkvirtualenv Python_3.8.10-PyQt_5.15.2 --copies
    ```
    **Note:** We will be installing PyQt 5.15.2 in the next section.

    **Info:**
    To deactivate your current workspace, simply run:
    ```
    $ deactivate
    ```

## Additional Libraries
1. Make sure you're in your `pyenv` workspace by running (replace `[VIRTUAL_ENV]` with the name supplied in step 8 above:
    ```
    $ workon [VIRTUAL_ENV]
    ```
2. Navigate to your virtual environment directory:
    ```
    $ cd [VIRTUAL_ENV]
3. You can then install the dependencies using `pip`:
    ```
    $ ./bin/python3.8 -m pip install numpy scipy colorlog netifaces zeroconf pyserial PyQt5==5.15.2 requests shapely trimesh keyring cryptography
    ```
    **Note:** We specify PyQt5's version 5.15.2 as the current version.


## SIP
1. Download SIP 4.19.24 from [here](https://www.riverbankcomputing.com/static/Downloads/sip/4.19.24/sip-4.19.24.tar.gz).
2. Extract the archive.
3. In the Terminal, navigate to the extracted folder:
    ```
    $ cd [SIP PATH]
    ```
4. Next, we will install SIP by running the following commands:
    ```
    $ python configure.py
    $ make
    $ make install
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
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DSIP_INCLUDE_DIRS=$VIRTUAL_ENV/include/python3.8 -DBUILD_STATIC=ON -DBUILD_PYTHON=ON -DBUILD_EXAMPLES=OFF -DPython3_EXECUTABLE=$VIRTUAL_ENV/bin/python3.8 -DPYTHON_LIBRARY=/Users/$USER/.pyenv/versions/3.8.10/Library/Frameworks/Python.framework/Versions/3.8/lib/libpython3.8.dylib ..
    $ make -j4
    $ make install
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
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DSIP_INCLUDE_DIRS=$VIRTUAL_ENV/include/python3.8 -DBUILD_STATIC=ON -DBUILD_PYTHON=ON -DPython3_EXECUTABLE=$VIRTUAL_ENV/bin/python3.8 -DPYTHON_LIBRARY=/Users/$USER/.pyenv/versions/3.8.10/Library/Frameworks/Python.framework/Versions/3.8/lib/libpython3.8.dylib ..
    $ make -j4
    $ make install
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
3. Configure and build `libCharon` using the following commands: 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DPython3_EXECUTABLE=$VIRTUAL_ENV/bin/python3.8 ..
    $ make -j4
    $ make install
    ```

## pynest2d
In order to build pynest2d, we first need to install nlopt, clipper, the Boost headers and the linest2d library.
1. nlopt can easily be installed via homebrew using the below command:
    ```
    brew install nlopt
    ```
2. Clipper cannot be installed via homebrew on macOS, so we have to download it and build it ourselves. The library can be downloaded from:
https://sourceforge.net/projects/polyclipping/files/clipper_ver6.4.2.zip
3. Extract the archive to a [CLIPPER PATH] and navigate to:
    ```
    $ cd [CLIPPER PATH]/cpp
    ```
4. Create a build directory and switch to it:
    ```
    $ mkdir build && cd build
    ```
5. Install this library to your environment.
    ```
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DCMAKE_CXX_FLAGS=-fPIC -DBUILD_SHARED_LIBS=OFF ..
    make
    make install
    ```
6. Set the `$CLIPPER_PATH` environment variable:
    ```
    $ export CLIPPER_PATH=$VIRTUAL_ENV
    ```
7. Download the Boost headers from [here](http://sourceforge.net/projects/boost/files/boost/1.67.0/boost_1_67_0.tar.bz2)
8. Extract the archive to a [BOOSTHEADERS PATH] and navigate to it:
    ```
    cd [BOOSTHEADERS PATH]
    ```
9. Copy the headers to your virtual environment:
    ```
    cp -r boost/ $VIRTUAL_ENV/include/boost
    ```
10. Clone the `libnest2d` repository to a directory of your choosing (replace `[LIBNEST2D PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/libnest2d.git [LIBNEST2D PATH]
    ```
11. Go to the repository's directory, create a build directory and switch to it.
    ```
    cd [LIBNEST2D PATH]
    mkdir build && cd build
    ```
12. Install this library to your environment.
    ```
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV ..
    make install
    ```
13. Clone the `pynest2d` repository to a directory of your choosing (replace `[PYNEST2D PATH]`):
    ```
    $ git clone https://github.com/Ultimaker/pynest2d.git [PYNEST2D PATH]
    ```
14. Go to the repository's directory, create a build directory and switch to it.
    ```
    $ cd [PYNEST2D PATH]
    $ mkdir build && cd build
    ```
15. Configure and build `pynest2d` using the following commands:
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV -DSIP_INCLUDE_DIRS=$VIRTUAL_ENV/include/python3.8 -DPython3_EXECUTABLE=$VIRTUAL_ENV/bin/python3.8 -DPYTHON_LIBRARY=/Users/$USER/.pyenv/versions/3.8.10/Library/Frameworks/Python.framework/Versions/3.8/lib/libpython3.8.dylib ..
    $ make -j4
    $ make install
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
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$VIRTUAL_ENV -DCMAKE_PREFIX_PATH=$VIRTUAL_ENV ..
    $ make -j4
    $ make install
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
    $ ln -s $VIRTUAL_ENV/bin/CuraEngine .
    ```
4. Link the `fdm_materials` to Cura by running the following command:
    ```
    $ ln -s [FDM_MATERIALS PATH] ./resources/materials
    ```
5. Add Uranium to the Python path by running the following command:
    ```
    $ export PYTHONPATH=[URANIUM PATH]:${PYTHONPATH}
    ```
6. Run Cura with the following command:
    ```
    $ python cura_app.py
    ```