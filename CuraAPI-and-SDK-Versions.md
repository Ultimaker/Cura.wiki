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
* Class Trust
* Enum OpenGLContext.OpenGlVersionDetect
* OpenGLContext.detectBestOpenGLVersion(force_compatibility)
* Class WorkspaceMetadataStorage

## Feature requests
Do you want to stably use functionality but there is no API for it yet? Feel free to submit a pull request or talk to one of the developers via the GitHub issues board about getting it supported. To get started, have a look at the [current API implementation](https://github.com/Ultimaker/Cura/blob/master/cura/API/__init__.py).