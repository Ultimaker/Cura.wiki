The instructions on this page will get you started developing Cura.


## Cura Setup
This section covers developing Cura.
We advise using Pycharm, we have preset run configurations that will make getting started easier. 

1. First install the build requirements listed [here](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#system-requirements).
   1. You only have to install these build requirements. All dependencies will be handled by Conan. 
2. Then [configure Conan](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#system-requirements)
   1. This step only needs to be done once for Cura/Uranium/CuraEngine. Unless you clear your conan cache.
3. Then [clone Cura](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#2-clone-cura).
   1. If you plan to work with Uranium and CuraEngine clone them all in the same root folder.
4. Now run [conan install](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#3-initialize-the-virtual-python-development-environment)
   1. This will install all dependencies required for Cura including CuraEngine, Uranium. This will take a long time on the first run.
   2. We advise using the -g PyCharmRunEnv argument here to get the Pycharm run configurations.
   
If you are using Pycharm you are ready to go, otherwise you must [activate the virtual environment](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#3-initialize-the-virtual-python-development-environment) 
each time you would like to start development and run cura from [the command line](You can now make changes to you Cura project and test them by running Cura. ).

![Gif of Cura starting](Resources/Cura-First-Start.gif)

You can now make changes to you Cura project and test them by running Cura. 

### Troubleshooting Conan
Here are some tips if you run into issues with conan.

- Make sure you have the [correct conan version](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#system-requirements) installed. You can check this with conan --version.
   - Try to force installing the correct version `pip install --force-reinstall -v "conan==X.XX.X"`. Where X.XX.X is the version specified in the [requirements](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#system-requirements) 
- Try deleting your [local conan cache](https://docs.conan.io/en/1.53/configuration/download_cache.html). You can do this with `conan remove "*" -f `
   - You must redo the [configure conan](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#1-configure-conan) and [conan install](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#3-initialize-the-virtual-python-development-environment) steps afterwards.
- Do not run conan install using `sudo`. This will mess up the permissions in your cache. 
   - If you have installed using sudo, delete your cache.
- Make sure you are not using our internal repository remotes.
   - `conan remote remove cura`

## Developing Uranium in Parallel to Cura
This section covers developing Cura and Uranium simultaneously.

1. First install the build requirements listed [here](https://github.com/Ultimaker/Uranium/wiki/Building-And-Developing#system-requirements).
   1. If you have done this for Cura you should have all of the requirements already.
2. Then [clone Uranium](https://github.com/Ultimaker/Uranium/wiki/Building-And-Developing#clone-uranium).

Before you can run Cura using your development version of Uranium **you must** put Uranium into editable mode. 
Conan stores local copies of all dependencies in ~/.conan. Editable mode links the Uranium dependency in ~/.conan/data/uranium/... 
to the development copy we cloned in step 2.

3. Inside your **Uranium** folder add conan as [editable](https://github.com/Ultimaker/Uranium/wiki/Building-And-Developing#developing-uranium--in-editable-mode)
   2. What you fill in here does not matter for local development. 
   3. Example: `conan editable add . uranium/5.4.0@jeff/testing`
4. Inside your **Cura** folder run [conan install](https://github.com/Ultimaker/Cura/wiki/Running-Cura-from-Source#3-initialize-the-virtual-python-development-environment) again with this flag `--require-override=uranium/<version>@<username>/<channel>`
   1. Example: `conan install . --build=missing --update -o cura:devtools=True -g VirtualPythonEnv -g PyCharmRunEnv --require-override=uranium/5.4.0@jeff/testing`
   2. Store this command somewhere, you will need to use this everytime you run conan install on Cura. 

To test if this worked, delete `Uranium/UM/Application.py`. Cura should fail to start because this file is missing.

### Pycharm Setup
We advise using Pycharm to develop Cura and Uranium in parallel. It offers excellent support for multi repository projects.

1. With the Cura Project open, navigate to File > Open.
2. Click Attach on the popup Dialog
3. Now you should have both Cura and Uranium open in the same window.

![](Resources/Cura-Adding-Uranium-Pycharm.gif)

5. Using the built-in git plugin, you can create branches for both projects simultaniously

![](Resources/Cura-Creating-Branch-Pycharm.gif)

[//]: # (## Developing CuraEngine)

[//]: # (This section covers developing CuraEngine and Cura simultaneously.)

[//]: # ()
[//]: # ()
[//]: # ()
[//]: # (## Developing a plugin)

[//]: # (This section cover developing a plugin with Cura)

