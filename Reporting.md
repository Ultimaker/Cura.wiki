
# Reporting Issues
Please create a github issue if you run into problems. You can do that [here](https://github.com/Ultimaker/Cura/issues).<br>
If you are creating an issue, please follow the provided template.

## Project File
If your Cura is not slicing a model as expected, please include a project file<br>
It's useful to share your projectfile. It contains the printer and settings we need for troubleshooting. <br>
To save a project file go _to File -> Save project_. <br>
Please make sure to .zip your project file. For big files, you may need to use WeTransfer or similar file-sharing sites.

![ezgif-3-349b3d234f](https://github.com/Ultimaker/Cura/assets/40423138/5a9751f2-bd34-4808-9752-6fde2e27516e)

## Cura Log
If your Cura is not behaving as expected, please include a log<br>
You can find your log file here:<br>
_Windows_: %APPDATA%\cura\<Cura version>\cura.log or usually C:\Users\\<your username>\AppData\Roaming\cura\<Cura version>\cura.log<br>
_MacOS_: $USER/Library/Application Support/cura/<Cura version>/cura.log<br>
_Ubuntu/Linux:_ $USER/.local/share/cura/<Cura version>/cura.log<br>


## Configuration Folder
If your Cura is not handling certain materials, or printers well, please include your configuration folder. <br>
You can share your configuration folder by:<br>
	1. Go to Help at the top bar of Cura<br>
	2. Select Show Configuration Folder<br>
	3. Select all the folders in there and create a zip OR go up a folder in your folder structure and zip your folder with the correct Cura version <br>

## Extensive Logging Plugin
If your Cura is not performing as fast as expected, please include the zip from the Extensive Logging Plugin <br>
To learn better about what's slowing your software down, could you install a plug-in that performs more extensive logging? <br>

[You can download it here]( https://marketplace.ultimaker.com/app/cura/plugins/UltimakerPackages/ExtensiveSupportLogging) <br>
After it's installed can you.... <br>
	1. Select Extensions<br>
	2. Select Remote Support<br>
	3. Start CPU profiler<br>
	4. Repeat your steps to reproduce. <br>
	5. Stop CPU profiler<br>
	6. Select Save Remote Support Archive<br>
	7. Go to the Marketplace<br>
	8. Select the gear icon <br>
	9. Uninstall Startup Optimiser<br>
	10. Share the Remote Support Archive Zip file here on Github<br>


## Missing Printer

If you are missing your printer please first check the [definitions list](https://github.com/Ultimaker/Cura/tree/main/resources/definitions) if your printer is already added and will be shipped with the next release. 

If your printer is not there,you or anyone else is more than welcome to work on adding this 3d printer and create a pull request yourself. You can find instructions on how to add a new 3D printer definition here: https://github.com/Ultimaker/Cura/wiki/Adding-new-machine-profiles-to-Cura 
If you are stuck in any way, please reach out! We are happy to help out. 

## Supported Operating Systems

If you are not sure if your Operating System is supported, [You can learn more about which version is compatible with your OS here](https://support.makerbot.com/s/article/1667337917781)<br>


