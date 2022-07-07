# Building a Cura installer from source

> **Note:** We're currently still in the process of updating our workflow how to run Cura from source. Although most of the workflow
> has been determined already, there are bound to be some changes along the way. If you run into any issues, please feel free to
> to open an issue on our Cura repository.

## Process description and workflow

> **Note:** Most notable changes compared to the previous workflow is the deprecation of `cura-build` and `cura-build-environment`.

Cura consists of a Python module in this repository and multiple other dependencies (C++, C++ Python bindings, Python modules) either
owned by Ultimaker or third-parties. Ultimaker owned repositories which are party of Cura will be build or exported with a GitHub Action on
a certain repository events, such as a push to a branch. These exported packages and/or binaries can then be used by other repositories when
required. This workflow greatly reduces complexity, maintenance and build time. The figure below shows the sequence diagram for an
individual repository.

![push-build](https://raw.githubusercontent.com/wiki/Ultimaker/Cura/Resources/push-build.svg)

C++ and C++ Python binding dependencies are now managed by [Conan](https://docs.conan.io/en/latest/), while the Python modules are managed
by [Pip](https://pip.pypa.io/en/stable/). Conan is the orchestrator for the complete installation and setting up the development
environment. All dependencies are build, stored and used in such away that interaction and 'pollution' of the global system should be
non-existing. Installing dependencies for Cura and initializing a Virtual Python environment to be used for creating the installer should be relatively easy.

## System requirements

For the above workflow to actually work, the following system requirements must first be met.

_Make sure that the binaries for the system dependencies can be found on the `PATH`

### Windows

- Windows 10 or higher
- Visual Studio with MSVC 2019 or higher
- Python 3.6 or higher
- CMake 3.20 or higher
- Ninja 1.10 or higher
- Conan 1.48 or higher
- NSIS 3.0 or higher

_Executing from the Powershell is preferred. Make sure that the binaries for the system dependencies can be found on the `PATH`_

### macOS

- macOS 10.15 or higher
- xcode 11.4 or higher
- apple-clang-9.0 or higher
- Python 3.6 or higher
- CMake 3.20 or higher
- Ninja 1.10 or higher
- Conan 1.48 or higher
- create-dmg
- codesign
- notarize (optional)

### Linux

- Ubuntu/Debian/Arch/Manjaro (glibc 2.28 or higher)
- gcc-9 or higher
- Python 3.6 or higher
- CMake 3.20 or higher
- Ninja 1.10 or higher
- Conan 1.48 or higher
- appimagetool

## Configuring Conan (All OSes)
```bash
pip install conan --upgrade
conan config install https://github.com/ultimaker/conan-config.git
conan profile new default --detect
```
 
**Community developers would have to remove the Conan `cura` repository because that one requires credentials.**
```bash
conan remote remove cura
```

## Initializing a Virtual Python Build Environment (All OSes)

> **Note:** The way we handle versions will probably change in the future. For now it has to be explicitly set.

Install the dependencies for the development environment and initialize a Virtual Python environment. If you want to use an Ultimaker
exported alpha or beta version you can perform a search for the available versions.

_use `-r cura-ce` instead of `-r cura` if you're a community developer_

```bash
conan search cura -r cura
```

Use the full version string, eg: `cura/5.1.0-alpha+1234@ultimaker/testing` or `cura/5.1.0@_/_` for an official release. 

```bash
conan install cura/5.1.0@_/_ --build=missing --update -g VirtualPythonEnv --json cura_inst/conan_install_info.json -if cura_inst
```

## Initializing a Virtual Python Build Environment with your own changes (All OSes)

If you want to create your own custom build with changes on your local computer, you should first export a Conan Cura package.
This should be performed in the root of your Cura repository.
```bash
conan export-pkg . cura/5.1.0-alpha+1234@pietje/testing
conan install cura/5.1.0-alpha+1234@pietje/testing --build=missing --update -g VirtualPythonEnv --json cura_inst/conan_install_info.json -if cura_inst
```

If you want to override one of the dependencies, e.q.: CuraEngine, you should create the package for CuraEngine when you are in the root
directory of your CuraEngine repository.
```bash
conan create . curaengine/5.1.0-alpha+1234@pietje/testing --build=missing --update
```

Afterwards you can override the requirement of CuraEngine when you perform the install command of Cura. 
```bash
conan install cura/5.1.0-alpha+1234@pietje/testing --build=missing --update --requirement-override= -g VirtualPythonEnv --json cura_inst/conan_install_info.json -if cura_inst
```

## Use the Virtual Python Environment to run pyinstaller (All OSes)

Activate the virtual build environment by executing the following command in the root directory of the Cura repository.

```bash
# For Linux/MacOS
source cura_inst/bin/activate
```

```powershell
# For Windows (Powershell)
.\cura_inst\Scripts\activate.ps1
```

Then execute the following command to Collect all the binaries.

```bash
pyinstaller cura_inst/Ultimaker-Cura.spec
```

This should create a folder called `dist` in the root directory of the Cura repository.
Which contains a folder `Ultimaker-Cura` from which you can run `Ultimaker-Cura.exe` or `./Ultimaker-Cura`

## Create the installer (Windows)

These steps should be performed from the `dist` folder.

FIXME: That script should really have less variables

```powershell
$Env:CURA_VERSION_MAJOR=5
$Env:CURA_VERSION_MINOR=1
$Env:CURA_VERSION_PATCH=0
$Env:CURA_VERSION_BUILD=1234
$Env:CURA_VERSION_FULL=5.1.0-alpha+1234

python ..\cura_inst\packaging\NSIS\nsis-configurator.py ".\Ultimaker-Cura" "..\cura_inst\packaging\NSIS\Ultimaker-Cura.nsi.jinja" "Ultimaker Cura" "Ultimaker-Cura.exe" "$Env:CURA_VERSION_MAJOR" "$Env:CURA_VERSION_MINOR" "$Env:CURA_VERSION_PATCH" "$Env:CURA_VERSION_BUILD" "Ultimaker B.V." "https://ultimaker.com" "..\cura_inst\packaging\cura_license.txt" "LZMA" "..\cura_inst\packaging\NSIS\cura_banner_nsis.bmp" "..\cura_inst\packaging\icons\Cura.ico" "Ultimaker-Cura-$Env:CURA_VERSION_FULL-Windows-X64.exe"
makensis /V2 /P4 Ultimaker-Cura.nsi
```

_After a 'short' periode of time you should have an installer ready to be deployed._

## Create the installer (MacOS)

These steps should be performed from the `dist` folder.

```bash
export CURA_VERSION_FULL=5.1.0-alpha+1234
python ../cura_inst/packaging/dmg/dmg_sign_noterize.py ../cura_inst . "Ultimaker-Cura-$CURA_VERSION_FULL-MacOS-X64.dmg"
```

## Create the AppImage (Linux)

These steps should be performed from the `dist` folder.

```bash
export CURA_VERSION_FULL=5.1.0-alpha+1234
python ../cura_inst/packaging/AppImage/create_appimage.py ./Ultimaker-Cura $CURA_VERSION_FULL "Ultimaker-Cura-$CURA_VERSION_FULL-Linux-X64.AppImage"
```
