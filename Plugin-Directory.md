## Plugin browser
Since Cura 2.7 there is a 'plugin browser' in Cura itself. It is renamed to 'Toolbox' in Cura 3.4. You can find it in the menu when you have opened Cura. If you want your plugin to be added to the Toolbox, please contact us via <plugins@ultimaker.com> and we can put it in the Toolbox.

## Getting started
We made some example plugins to help people get started with creating their own plugins. Each of these contains documentation and in-line comments about the functionality of the plugin.

* [Filereader Plugin](https://github.com/Ultimaker/UraniumExampleFileReaderPlugin)
* [Tool Plugin](https://github.com/Ultimaker/UraniumExampleToolPlugin)
* [OutputDevice Plugin](https://github.com/Ultimaker/UraniumExampleOutputDevicePlugin)
* [Extension Plugin](https://github.com/Ultimaker/UraniumExampleExtensionPlugin)

You can also look into the [plugins directory](https://github.com/Ultimaker/Cura/tree/master/plugins) of Cura. These are the plugins we ship with Cura by default and contains a wide variety of plugin types and functionality.

Even more details can be found on the [Wiki](https://github.com/Ultimaker/Uranium/wiki/Creating-plugins) of the underlying Uranium framework.

## Checklist
Submitted plugins will be reviewed using the following checklist. To submit a plugin, send an email to <plugins@ultimaker.com>.

 * When installing/installed Cura should never crash (also when there is no network or target application)
 * It should be compatible with all operating systems Cura supports. You can 'disable' the plugin but no crashes.
 * The plugin shouldn't update itself 'outside of' our plugin store. We do want to check what gets distributed with Cura.
 * Check for virus/trojans.
 * A plugin should not send user data.
 * Plugins only touch their own preferences.
 * If you want you plugin to have a license you should add a license file. It can be Open Source or closed, up to you. No license is also a [license](https://choosealicense.com/no-permission/)
 * When a major update is done, there should be a changelog.
 * What versions of Cura are compatible with the plugin.
 * There should be a support e-mail address and website.
 * Max of 50 MB.
 * The owner of the plugin should be allowed to use all the software that is in the plugin.

## 3rd party plugins
* [OctoPrint Plugin](https://github.com/fieldofview/OctoPrintPlugin): Send printjobs directly to OctoPrint and monitor their progress in Cura.
* [OctoprintUpload](https://github.com/ad1217/OctoprintUpload): uploads output gcode to an OctoPrint server.
* [Print Cost Calculator](https://github.com/nallath/PrintCostCalculator): adds an extra window that shows the print cost
* [Post Processing Plugin](https://github.com/nallath/PostProcessingPlugin): allows for user created scripts for post processing
* [Barbarian Plugin](https://github.com/nallath/BarbarianPlugin): allows to quickly convert models in inches to metric
* [Auto orientation](https://github.com/nallath/CuraOrientationPlugin): Calculate the optimal orientation for a model.
* [X3G Writer](https://github.com/Ghostkeeper/X3GWriter): Adds support for exporting X3G files.
* [Electric Print Cost Calculator Plugin](https://github.com/zoff99/ElectricPrintCostCalculator): Calculate the electric costs of a print.