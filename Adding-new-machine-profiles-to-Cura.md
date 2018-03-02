## Getting started
If your make of printer is not in the list of supported printers, and using the `Custom FDM Printer` does not offer enough flexibility, you can use [this](https://github.com/Ultimaker/Cura/blob/master/resources/definitions/ultimaker_original.def.json) as a template.

* Change the machine ID to something unique
* Change the machine_name to your printer's name
* If you have a 3D model of your platform you can put it in `resources/meshes` and put its name under platform
* Set your machine's dimensions with `machine_width`, `machine_depth`, and `machine_height`
* If your printer's origin is in the center of the bed, set `machine_center_is_zero` to true.
* Set your print head dimensions with the `machine_head_shape` parameters
* Set the start and end gcode in `machine_start_gcode` and `machine_end_gcode`

Once you are done, put the profile you have made into `resources/definitions`, or in `definitions` the user settings folder.

## Dual- or multi-extrusion
If you want to make a definition for a multi-extrusion printer, have a look at [this](https://github.com/Ultimaker/Cura/blob/master/resources/definitions/ultimaker_original_dual.def.json) as a template, along with the two extruder definitions it references [here](https://github.com/Ultimaker/Cura/blob/master/resources/extruders/ultimaker_original_dual_1st.def.json) and [here](https://github.com/Ultimaker/Cura/blob/master/resources/extruders/ultimaker_original_dual_2nd.def.json)

## Examples
 * Other printer definitions can be found [here](https://github.com/Ultimaker/Cura/tree/master/resources/definitions)
 * Different extruders can be found [here](https://github.com/Ultimaker/Cura/tree/master/resources/extruders)
 * Material and Quality profiles (for the UM3) can be found [here](https://github.com/Ultimaker/Cura/tree/master/resources/quality/ultimaker3)

## Publishing
To publish your new machine definition and qualities, please submit a pull request on the `master` branch of the [Ultimaker/Cura](https://github.com/Ultimaker/Cura) repository.

## Questions
If you have made your profiles we would be very happy to add them to Cura, please contact us.