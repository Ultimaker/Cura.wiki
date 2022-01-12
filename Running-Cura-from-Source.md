If you are interested in working on Cura you will probably want to run
it from source. The links below explain how to do this on Windows,
macOS, and Ubuntu (if you use another Linux distribution you are
probably comfortable adapting the steps as necessary).

> **Note:** It is _not_ necessary to do anything with the `cura-build`
repository. This is used exclusively for building distributable binaries
of the software.

## Set-Up Instructions
- [[Windows|Running Cura from Source on Windows]]
- [[macOS|Running Cura from Source on macOS]]
- [[macOS - without pyenv|Running Cura from Source on macOS without pyenv]]
- [[Ubuntu|Running Cura from Source on Ubuntu]]
- [[openSUSE|Running Cura from Source on openSUSE]]

## Dependencies
Each set-up page explains in detail how to install the required
dependencies to build from source, however they are listed here to
provide an overview of the needed ingredients.

### Python and PyQt
Most of Cura is written in Python and uses Qt for the user interface.

### Uranium
Uranium is a Python framework for building 3D-related applications. It's
not 3D-printing specific, but contains many useful classes for managing
settings, 3D-scenes, and more.

### CuraEngine
CuraEngine is the slicing engine used by Cura. It forms the "back-end"
of Cura, and unlike the rest of Cura is written in C++.

### Arcus
The Arcus library is used to communicate between Cura and CuraEngine. It
is what is responsible for sending your models to the slicer and
returning the G-Code to the user interface.

### Savitar, pynest2d, Charon
[Savitar](https://github.com/Ultimaker/libSavitar), [pynest2d](https://github.com/Ultimaker/pynest2d) and [libCharon](https://github.com/Ultimaker/libCharon) are Python packages developed in-house for Cura. They are only necessary for the Python environment, and used by Cura to speed things up in C or just to separate the development process and have a cleaner API.

***

### Sub-Dependencies
The above dependencies also have some sub-dependencies which are listed
below:

- `numpy`
- `scipy`
- `protobuf`
- `pyserial`
- `sip`
- `libnest2d`
- `Clipper`
- `Boost`, headers only