### Contents

1. [Xcode & Command Line Tools](#xcode--command-line-tools)
2. [CMake & Command Line Tools](#cmake--command-line-tools)
3. [Homebrew](#homebrew)
4. [Python 3.6.4 & Virtual Environments](#python-364--virtual-environments)
5. [Additional Libraries](#additional-libraries)
6. [SIP](#sip)
7. [protobuf](#protobuf)
8. [Arcus](#arcus)
9. [CuraEngine](#curaengine)
10. [Cura & Uranium](#cura--uranium)

### Notes
- These instructions use `pyenv` to create a virtual environment for your Python projects. This can be very helpful for later reconfiguration and trouble shooting, but is not necessary if you do not wish to do it.
- These instructions also use bracketed text in all-capitals to signify places where you should type your own information. For example, a path might be written as: `~/[USERNAME]` or `[PATH TO CURA REPO]` and should have the text (including brackets) be replaced.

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

## Python 3.6.4 & Virtual Environments
`pyenv` is used to install, remove, and switch between different versions of Python. This is very useful for the macOS development set-up because by default macOS comes with and uses Python 2.7, which is now legacy (vs. Python 3.x, the current version). We will also install two more packages to facilitate the sandboxing of the dependencies.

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
    export WORKON_HOME="/Users/[USERNAME]/[WORKSPACE]"
    eval "$(pyenv init -)"
    pyenv virtualenvwrapper
    ```
4. Press `Ctrl + X` to close, and press `Y` to save the changes to the file.
5. To ensure it has installed correctly, open a new Terminal window and run the following command:
    ```
    $ pyenv
    ```
    You should see an output with the pyenv version, and usage commands.
6. Although macOS includes Python, it uses version 2.7 which is getting quite old. We will install version 3.6.4 and force macOS to use that version, using `pyenv`. To install Python 3.6.4, run the following command in Terminal:
    ```
    $ pyenv install 3.6.4
    ```
    If you now run...
    ```
    $ pyenv global
    ```
    ...you will see that the `system` version is still the default global version.
7. To set 3.6.4 as our default global, run the following command:
    ```
    $ pyenv global 3.6.4
    ```
    If you now run...
    ```
    $ pyenv global
    ```
    ...you will see that the global version is now set to 3.6.3.
8. We will now create a virtual workspace for working on Cura. Give it a descriptive name:
    ```
    $ mkvirtualenv Python_3.6.4-PyQt_5.8.2
    ```
    **Note:** We will be installing PyQt 5.8.2 in the next section.
    To deactivate your current workspace, simply run:
    ```
    $ deactivate
    ```
## Additional Libraries
1. Make sure you're in your `pyenv` workspace by running (replace `[VIRTUALENV]` with the name supplied in step 8 above:
    ```
    $ workon [VIRTUALENV]
    ```
2. You can then install the dependencies simply using `pip3`:
    ```
    $ pip3 install numpy scipy colorlog netifaces zeroconf pyserial PyQt5==5.8.2
    ```
    **Note:** We specify PyQt5's version as 5.8.2 as the current version, 5.9, has many bugs that prevent Cura from functioning properly.

## SIP
1. Download SIP 4.19 from [here](https://pypi.python.org/pypi/SIP/4.19#downloads).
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

## protobuf
1. Clone the `protobuf` repository to a directory of your choosing (replace `[PROTOBUF PATH]`):
    ```
    $ git clone google@github.com:protobuf /[PROTOBUF PATH]
    ```
    **Note:** This step assumes you have Git installed. If not, download and install it from [here](https://git-scm.com/download/mac).
2. After you've cloned the repository, make sure you switch to a branch using at least version 3.2.0:
    ```
    $ git checkout 3.5.x
    ```
3. Go to the repository directory, and create a build directory and switch to it (there is already a `build` directory so we call ours `build-dir`):
    ```
    $ cd [PROTOBUF PATH]
    $ mkdir build-dir && cd build-dir
    ```
4. Configure and build `protobuf` using the following commands (make sure to replace `[WORKSPACE]` with the path where your `pyenv` virtual environments are, and `[VIRTUALENV]` with the current virtual environment):
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=[WORKSPACE]/[VIRTUALENV] -DCMAKE_PREFIX_PATH=[WORKSPACE]/[VIRTUALENV] -Dprotobuf_BUILD_TESTS=OFF ../cmake
    $ make -j4
    $ make install
    ```
    **Note:** If you are not using workspaces, you can leave off some of the flags:
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -Dprotobuf_BUILD_TESTS=OFF ../cmake
    $ make -j4
    $ make install
    ```

## Arcus
1. Clone the `libArcus` repository to a directory of your choosing (replace `[LIBARCUS PATH]`):
    ```
    $ git clone Ultimaker@github.com:libArcus /[LIBARCUS PATH]
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd [LIBARCUS PATH]
    $ mkdir build && cd build
    ```
3. Configure and build `libArcus` using the following commands (make sure to replace `[WORKSPACE]` with the path where your `pyenv` virtual environments are, and `[VIRTUALENV]` with the current virtual environment): 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=[WORKSPACE]/[VIRTUALENV] -DCMAKE_PREFIX_PATH=[WORKSPACE]/[VIRTUALENV] -DBUILD_STATIC=ON -DBUILD_PYTHON=ON -DBUILD_EXAMPLES=OFF ..
    $ make -j4
    $ make install
    ```
    **Note:** If you are not using workspaces, you can leave off some of the flags:
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_STATIC=ON -DBUILD_PYTHON=ON -DBUILD_EXAMPLES=OFF ..
    $ make -j4
    $ make install
    ```
4. Make sure you link Arcus to the Python 3.6 directory by running:
    ```
    $ sudo ln -s /usr/local/lib/python3/site-packages/Arcus.so /usr/local/lib/python3.6/site-packages/Arcus.so
    ```

## Uranium
1. Uranium only needs to be cloned, and later included in the Python path, but not built. Clone the `Uranium` repository to a directory of your choosing (replace `[URANIUM PATH]`):
    ```
    $ git clone Ultimaker@github.com: Uranium /[URANIUM PATH]
    ```

## CuraEngine
1. Clone the `CuraEngine` repository to a directory of your choosing (replace `[CURAENGINE PATH]`):
    ```
    $ git clone Ultimaker@github.com:CuraEngine /[CURAENGINE PATH]
    ```
2. Go to the repository directory, and create a build directory and switch to it:
    ```
    $ cd [CURAENGINE PATH]
    $ mkdir build && cd build
    ```
3. Configure and build `CuraEngine` using the following commands (make sure to replace `[WORKSPACE]` with the path where your `pyenv` virtual environments are, and `[VIRTUALENV]` with the current virtual environment): 
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=[WORKSPACE]/[VIRTUALENV] -DCMAKE_PREFIX_PATH=[WORKSPACE]/[VIRTUALENV] ..
    $ make -j4
    $ make install
    ```
    **Note:** If you are not using workspaces, you can leave off some of the flags:
    ```
    $ cmake -DCMAKE_BUILD_TYPE=Release ..
    $ make -j4
    $ make install
    ```

## Cura & Uranium
1. Clone the `Cura`, `Uranium`, and `fdm_materials` repositories to directories of your choosing (replace `[CURA PATH]`, `[URANIUM PATH]`, and `[FDM_MATERIALS PATH]`):
    ```
    $ git clone Ultimaker@github.com:Cura /[CURA PATH]
    $ git clone Ultimaker@github.com:Uranium /[URANIUM PATH]
    $ git clone Ultimaker@github.com:fdm_materials /[FDM_MATERIALS PATH]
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
    $ ln -s [FDM_MATERIALS PATH] fdm_materials
    ```
5. Add Uranium to the Python path by running the following command:
    ```
    $ export PYTHONPATH=/Users/i.paschal/Code/Ultimaker/Uranium:${PYTHONPATH}
    ```
6. Run Cura with the following command:
    ```
    $ python cura_app.py
    ```