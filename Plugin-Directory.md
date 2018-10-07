Plugins are a type of package. They are available through the Ultimaker Cura Toolbox since Cura 3.4. For more details on packages and their distribution, have a look at [creating packages](https://github.com/Ultimaker/Cura/wiki/Creating-Packages)

## Getting started
We made some example plugins to help people get started with creating their own plugins. Each of these contains documentation and in-line comments about the functionality of the plugin.

* [Filereader Plugin](https://github.com/Ultimaker/UraniumExampleFileReaderPlugin)
* [Tool Plugin](https://github.com/Ultimaker/UraniumExampleToolPlugin)
* [OutputDevice Plugin](https://github.com/Ultimaker/UraniumExampleOutputDevicePlugin)
* [Extension Plugin](https://github.com/Ultimaker/UraniumExampleExtensionPlugin)

You can also look into the [plugins directory](https://github.com/Ultimaker/Cura/tree/master/plugins) of Cura. These are the plugins we ship with Cura by default and contains a wide variety of plugin types and functionality.

Even more details can be found on the [Wiki](https://github.com/Ultimaker/Uranium/wiki/Creating-plugins) of the underlying Uranium framework.

## SDK
For details on how to interact with Cura from your plugin, have a look at our [SDK section](https://github.com/Ultimaker/Cura/wiki/SDK).

## Checklist
Plugins have the same [requirements as packages](https://github.com/Ultimaker/Cura/wiki/Creating-Packages#requirements).

## Examples of 3rd party plugins
See the following examples of plugins for more coding details:

* [OctoPrint Plugin](https://github.com/fieldofview/OctoPrintPlugin): Send print jobs directly to OctoPrint and monitor their progress in Cura.
* [OctoprintUpload](https://github.com/ad1217/OctoprintUpload): uploads output gcode to an OctoPrint server.
* [Print Cost Calculator](https://github.com/nallath/PrintCostCalculator): adds an extra window that shows the print cost
* [Post Processing Plugin](https://github.com/nallath/PostProcessingPlugin): allows for user created scripts for post processing
* [Barbarian Plugin](https://github.com/nallath/BarbarianPlugin): allows to quickly convert models in inches to metric
* [Auto orientation](https://github.com/nallath/CuraOrientationPlugin): Calculate the optimal orientation for a model.
* [X3G Writer](https://github.com/Ghostkeeper/X3GWriter): Adds support for exporting X3G files.
* [Electric Print Cost Calculator Plugin](https://github.com/zoff99/ElectricPrintCostCalculator): Calculate the electric costs of a print.