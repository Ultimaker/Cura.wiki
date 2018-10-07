> **Note:** Cura 3.4 introduces a new package system as a means of distributing plugins but also other resources in the future. The release of Cura 4.0 in mid- to late-2018 will finalize the transition from the old plugins infrastructure to the new packages infrastructure.

> **Note:** Ultimaker will release an automated way to build and distribute packages. This document refers to this tool several times. Package authors will only have to fill out some forms and upload their source files as zip. Please contact us via `plugins@ultimaker.com` to get early access to this functionality.

----

## Getting Started
How to get started depends a lot on what kind of resources you want to include in your package.

### Plugins
To submit a plugin, first write and 'build' your plugin. You can find more information about this on [[Plugins|Plugin Directory]]. If you're already familiar with writing plugins, nothing has changed for you.

To publish a plugin, just make a zip archive from the root folder of your plugin. The root folder should have the same name as your package ID. Then use the Ultimaker portal to upload the source files in the "Edit release" screen.

### Materials
Cura also supports packages that contain a set of material and quality files. These allow material manufacturers to extend Cura with the needed settings for their materials.

To publish a material/quality set, just make a zip archive from a folder containing all your material (`.xml.fdm_material`) and quality (`.inst.cfg`) files. Then use the Ultimaker portal to upload the source files in the "Edit release" screen.

For more information about the Ultimaker material support program, please contact plugins@ultimaker.com.

----

## Requirements
- When installing/installed Cura should never crash (also when there is no network or target application).
- The package should be compatible with all operating systems Cura supports. In the case of a plugin, it can be 'disabled' by default on certain operating systems, but never crash.
- The package shouldn't update itself 'outside of' our package infrastructure. We do want to check what gets distributed with Cura.
- Check for virus/trojans (for example, use [VirusTotal](https://www.virustotal.com/#/home/upload) to check against many common virus scanners).
- The contents of a package should not send user data.
- The contents of a package should only touch their own preferences.
- The package should have a license file in the root directory.
- When a major update is done, there should be a changelog included in the package.
- Max of 50 MB.
- The owner of the package should be allowed to use all the software that is in the package.

## Naming
Packages should not include the package type. Plugins however can include the plugin type. For example:

- **Bad:** OctoprintPlugin
- **Good:** OctoprintIntegration

- **Bad:** RotatePlugin
- **Good:** RotateTool

Packages should not have other metadata such as author names or version numbers included in the name. For example:

- **Bad:** Custom Support by Ian
- **Good:** CustomSupport

- **Bad:** PrintologyPLA v3
- **Good:** PrintologyPLA

Additional guidelines to follow in the future

----

> **Note:** The key difference is that packages may contain plugins, but may contain other resources as well. This means packages are a sort of wrapper for plugins, and shouldn't affect how your plugin works, only how it is distributed to users.

> **Note:** Ultimaker reserves the right to request changes