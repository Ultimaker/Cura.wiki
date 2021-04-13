Cura offers an SDK for plugins to interact with the software. Previously, plugins called a variety of Python methods exposed in Cura. From now on, we want to move functionality to an SDK layer that is more stable to use between Cura releases. Internally, this layer is known as `Cura.API`.

## SDK Versioning

Each Cura release can have changes in its API, and this will be accompanied by a change in the SDK version. In the [Change log](https://github.com/Ultimaker/Cura/wiki/CuraAPI-and-SDK-Versions#change-log) section below, you can find all SDK versions and the corresponding Cura release versions.

Since Cura 4.0, the SDK version starting using semantic versioning, i.e. a number like `1.2.3`. Below is a few examples showing which SDK versions of a plugin is considered _compatible_ with a Cura SDK version:

Suppose Cura has SDK version `6.5.0`.
* Only plugins that support SDK versions `6.5.x` is **compatible** because it's a patch version and it should not contain API-breaking changes.
* SDK versions such as `6.7.x` and `6.8.x` are **not compatible** with `6.5.0` because they have minor version changes that can introduce new features. Those new features will not be present in `6.5.0`.
* SDK versions such as `6.1.0` and `6.4.0` are **compatible** because `6.5.0` contains all features in those versions.
* SDK versions such as `5.x.y` and `7.a.b` are **not compatible** because their different major version numbers suggest breaking changes in the API.

### Supporting multiple SDK's
It is possible for a plugin to support multiple SDK versions. First and foremost, the `supported_sdk_versions` property in the plugin.json file needs to be set. All versions that are supported can be placed in a list for this property. 

When supporting multiple SDK's with a single plugin, it's fairly likely that different instances of plugin objects need to be provided, depending on the SDK version of Cura. The best way to do this is to make use of the `register(app)` function in the `__init__` of the plugin. By checking at this point what the SDK version of the app is, different results can be returned. An example of this (although it provides different objects based on the operating system, the concept is the same) can be found in the `RemovableDriveOutputDevice` plugin. 

## Getting started
To use the API in your plug-in, simply get the API object from CuraApplication:

```python
# The application instance is often already passed into the main class of your plugin.
def __init__(application: "CuraApplication") -> None:
    self._api = application.getCuraAPI()

# or

# Otherwise, just call getInstance() on the CuraApplication class to get it.
from cura.CuraApplication import CuraApplication
api = CuraApplication.getInstance().getCuraAPI()

# or

# As a final resort, you can also create a new instance of CuraAPI yourself, but this is deprecated.
from cura.API import CuraAPI
api = CuraAPI()
```

Now you can use the public properties on `api`.

## Functionality
* [Ultimaker Account](https://github.com/Ultimaker/Cura/wiki/SDK-account)
* [Backups](https://github.com/Ultimaker/Cura/wiki/SDK-backups)

## Change log

### Cura 3.5.0 (SDK 5)
* The official Cura API class is made available to make upgrading between versions more stable.

### Cura 3.5.1 (SDK 5)
* No SDK changes in this release.

### Cura 3.6 (SDK 5)
* The [Ultimaker Account](https://github.com/Ultimaker/Cura/wiki/SDK-account) functionality was added to the SDK. Developers can use the API class in Cura to interact with this functionality. No SDK version change was done as the SDK version is not yet semantic (but will be from the next release onward) and the new functionality is only used by a single plugin from Ultimaker.

### Cura 4.0 (SDK 6.0.0)
* The UI has gotten a major overhaul, all plugins doing something with the UI (QML) should be updated.
* The settings 'Minimum support area' and 'minimum support interface' have been added.
* Output devices can now specify which type of output they are (USB, networking, butt).
* New login functionality with an Ultimaker Account was added.

### Cura 4.1 (SDK 6.1.0)
* In order to connect Cura to printers, plug-ins can use the DiscoveredPrintersModel. The plug-in finds a bunch of printers, the user can select a printer and then the plug-in can register the printer in Cura and make it active.
* The flow when first time users run Ultimaker Cura has changed. Now it shows a wizard-like dialog showing some pages one after the other. If a plug-in wants to make use of it, the best option is to create a model based on the WelcomePagesModel (as an example, take a look at AddPrinterPagesModel).

### Cura 4.2 (SDK 6.2.0)
* Orthogonal view has been added and plug-ins can display things differently depending on this view.
* There is now a list model for all the objects on the build plate: ObjectsModel.
* New settings were added to control the flow of different parts of the prints, such as infill, walls, skin, and so on. The print profiles can now make use of these settings.

### Cura 4.3 (SDK 6.3.0)
* Some modifications have been made to be able to select a single triangle in a model. (Used for instance in the 'lay flat by face' option.)
* Architectural changes to allow display information about peripherals in the printer output device.

### Cura 4.4 (SDK 7.0.0)
* Major refactor to the Container system, which had to result in API rework to facilitate the Intent profiles. (For a lot of actions, instead of `...Manager`, please now use `ContainerTree`.)

### Cura 4.5 (SDK 7.1.0)
New additions:
* SentryLogger plug-in
* CuraApplication.installPackageViaDragAndDrop(file_url)
* CuraApplication.getInstance() to return the correct type
* AuthorizationRequestServer.setState(state)
* LocalAuthorizationServer.start(verification_code, state)
* ConvexHullDecorator.getPrintingArea()
* ExtruderManager.getInitialExtruderNr()
* MachineManager.getAllSettingKeys()
* ImageReaderUI.onColorModelChanged(value)
* ImageReaderUI.onTransmittanceChanged(value)
* SimulationView.recalculateStartEndElements()
* New classes in Toolbox: CloudApiModel, CloudPackageChecker, CloudPackageManager, DiscrepanciesPresenter, DownloadPresenter, LicenseModel, LicensePresenter, RestartApplicationPresenter, SubscribedPackagesModel, SyncOrchestrator, UltimakerCloudScope
* Toolbox.launch()
* Toolbox.onLicenseAccepted()
* Toolbox.onLicenseDeclined()
* Toolbox.setViewCategoryToMaterials()
* Toolbox.getWebMarketplaceUrl(page)
* VersionUpgrade44to45 plug-in
* class XmlMaterialProfile.PluginInfo
* Application.getAppFolderPrefix()
* Controller.setCameraPosition(x_position, y_position, z_position)
* Controller.setLookAtPosition(x_look_at_position, y_look_at_position, z_look_at_position)
* Controller.setCameraZoomFactor(camera_zoom_factor)
* Logger.debug(message)
* Logger.info(message)
* Logger.warning(message)
* Logger.error(message)
* Logger.critical(message)
* MeshData.getFaceNodes(face_id)
* Signal PackageManager.packageInstalled
* PackageManager.getUserInstalledPackages()
* PackageManager.dismissAllIncompatiblePackages(incompatible_packages)
* PackageManager.getDismissedPackages()
* PackageManager.reEvaluateDismissedPackages(subscribed_packages_payload, sdk_version)
* PackageManager.removeFromDismissedPackages(package)
* PluginRegistry.setCheckIfTrusted(check_if_trusted)
* PluginRegistry.getCheckIfTrusted()
* ControllerProxy.setCameraPosition(x_position, y_position, z_position)
* ControllerProxy.setLookAtPosition(x_look_at_position, y_look_at_position, z_look_at_position)
* ControllerProxy.setCameraZoomFactor(camera_zoom_factor)
* QtApplication.resetWorkspace()
* QtApplication.getHttpRequestManager()
* QtApplication.applicationDisplayName()
* QtRenderer.reRenderLast()
* Camera.getInverseWorldTransformation()
* Camera.getCameraLightPosition()
* ContainerRegistry.setExplicitReadOnly(container_id)
* ContainerRegistry.isExplicitReadOnly(container_id)
* ContainerRegistryInterface.setExplicitReadOnly(container_id)
* ContainerRegistryInterface.isExplicitReadOnly(container_id)
* SettingDefinitionsModel.collapseRecursive(key)
* SettingDefinitionsModel.collapseAllCategories()
* SettingDefinitionsModel.onExpandedChanged()
* Classes HttpRequestData, HttpRequestManager, HttpRequestScope, TaskManager

### Cura 4.6 (SDK 7.2.0)
* The `setting_version` is now at 14.
* Class Trust
* Enum OpenGLContext.OpenGlVersionDetect
* OpenGLContext.detectBestOpenGLVersion(force_compatibility)
* Class WorkspaceMetadataStorage

### Cura 4.7 (SDK 7.3.0)
* The `setting_version` is now at 15.
* The new `ConnectionStatus` class shows whether the user has a connection with the internet. Request it via `HttpRequestManager.isInternetReachable`.
* A new `FastConfigParser` class is a version of Python's `configparser.ConfigParser` with better performance, but fewer features.
* Tool handles can now register extra widgets with their own colour.
* `SettingDefinition` is now hashable, so it can be used in a set or as key of a `dict`.
* `SettingDefinition.matchesFilter` now also looks through setting descriptions.
* The `Account` class now has a number of functions to synchronize with the account information online.
* A new `SyncState` QML element shows an icon and a message with the synchronization state with the account.
* The new `DiscoveredCloudPrintersModel` shows a list of the printers the user can reach on his account.
* The `QtRenderer` class now has a function `addRenderBatch` and tracks named render batches through `getNamedBatch`.
* `CuraSceneNode` now has a function `isSupportMesh` to know whether the model is a support mesh.
* `SceneNode` now has a function `getCachedNormalMatrix` that gets the normalized transformation matrix from cache.
* `ExtruderManager.registerExtruder` is removed as it was dysfunct. Directly add it to the machine instance instead.
* `SettingOverrideDecorator` now has functions like `isCuttingMesh` to detect the mesh type.
* `ObjectsModel` now contains roles for extruder number, number of per-object settings and the mesh type.
* `UltimakerCloudAuthentication` was renamed to `UltimakerCloudConstants` and contains the URL for the Digital Factory.
* `MeshBuilder` has a function `resetNormals` that erases the mesh's own normals, causing it to reconstruct the normals from the vertices.
* The `Trust` class has a function `removeCached` that clears `__pycache__` folders before validating keys.
* The `VersionUpgrade` parent class has a function `getCfgVersion` that uses a fixed convention to get version numbers from a CFG file.
* A new QML widget `TertiaryButton` is a less salient button than the `SecondaryButton`.
* A new QML widget `ScrollView` is a stylized scrollview in Cura's style.
* A new QML widget `AddCloudPrintersView` shows a form where users can add cloud printers from their account.
* A new setting "Scene Has Support Meshes" indicates whether there are any support meshes in the scene.
* A new setting "Always Write Active Tool" indicates whether the firmware changes tools when a `T` parameter is encountered in heating commands.
* A new setting "Support Structure" allows choosing between normal and tree support. It replaces "Enable Tree Support".
* A new setting "Support Stair Step Minimum Slope" prevents stair-stepping on very shallow slopes.
* Spaghetti Infill was removed.
* Printer build plate meshes can now use 3MF and other multi-mesh formats.
* A new printer "Smoothieware" is added to serve as basis for printers with Smoothieware firmware.

### Cura 4.8 (SDK 7.4.0)
* The setting version has been incremented to 16.
* A new `Nest2dArrange` class is added that arranges objects more efficiently.
* The `Arrange` class has been deprecated. Use Nest2dArrange instead.
* `BuildVolume` has new functions to get its current width, height and depth.
* `CuraContainerStack` now has a specialised function `getProperty` that gets the `settable_per_extruder` property properly.
* `MachineManager` has a new signal that triggers when the number of custom setting overrides changes.
* `Polygon.approximatedCircle` now accepts a parameter as to how many segments the approximated circle should have.
* `Polygon` has a new function `scale` that applies a linear scale.
* `PluginRegistry.setCheckIfTrusted` has a new parameter that allows using symlinks when running from source, but not while plug-in signatures are checked.
* `Trust` has a new function `setFollowSymlinks` that allows you to configure that it needs to follow symlinks when running from source.

### Cura 4.9 (SDK 7.5.0)
* Cura now runs on CPython 3.8.8, bringing support for Python 3.8.
* Cura's interface now runs on Qt 5.15.2, which brings new GUI functionality.
* Cura now comes with OpenSSL 1.1.1, bringing support for newer types of SSL connections.
* Cura's Ultimaker Account log-in token now has access to the Ultimaker Digital Library.
* A new plug-in type is added, File Provider, which is intended to denote sources of where Cura can open model or project files from. These plug-ins are listed in the "File -> Open" menu.
* The file providers can be listed with `UM.Application.Application.getFileProviders`.
* Setting Visibility Preset files now have a version number, so that they can be upgraded. Files without version number will be seen as version 1 (and thus upgraded when starting 4.9 or later for the first time).
* Added support for storing things on the keyrings of MacOS and Windows through the `KeyringAttribute` class. Linux is not supported.
* The What's New pages can now have subpages, each with an image and a text.
* The simulation view has new methods `getShowStarts` and `setShowStarts` to enable or disable the showing of extrusion starting points.
* A new QML element was added: TableView. This is a themed version of QML's own TableView.
* The `Matrix` class has a new function `pseudoinvert` which does a Moore-Penrose pseudoinvert.
* A new operation type was added for the undo stack, the `GravityOperation` which moves the model down to Z=0.
* A new class `ProjectOutputDevice` represents locations where Cura can store project files, which are made accessible through the "File -> Save" menu.
* The `DeviceManager` class now has functions `getProjectOutputDevices`, `addProjectOutputDevice` and `removeProjectOutputDevice` to add project output devices.
* The `WorkspaceFileHandler` class now has a `setEnabled` and an `enabled` function, to be able to disable them temporarily.
* The `WorkspaceMetadataStorage` class has an easier to use function `getPluginMetadataEntry` to get a specific metadata entry instead of all of the metadata at once.

## Feature requests
Do you want to stably use functionality but there is no API for it yet? Feel free to submit a pull request or talk to one of the developers via the GitHub issues board about getting it supported. To get started, have a look at the [current API implementation](https://github.com/Ultimaker/Cura/blob/master/cura/API/__init__.py).