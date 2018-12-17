Cura offers an SDK for plugins to interact with the software. Previously, plugins called a variety of Python methods exposed in Cura. From now on, we want to move functionality to an SDK layer that is more stable to use between Cura releases. Internally, this layer is known as `Cura.API`.

## Getting started
To use the API in your plugin, simply create a new instance of it:

```python
# The application instance is often already passed into the main class of your plugin.
def __init__(application: "CuraApplication") -> None:
    self._api = application.getCuraAPI()

# or

# Otherwise, just call getInstance() on the CuraApplication class to get it.
from cura.CuraApplication import CuraApplication
api = CuraApplication.getInstance().getCuraAPI()

# or

# As final resort, you can also create a new instance of CuraAPI yourself, but this is deprecated.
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
* Output devices can now specify which type of output they are (USB, networking, cloud).
* More info to be added soon...

## Feature requests
Do you want to stably use a functionality but there is no API for it yet? Feel free to submit a pull request or talk to one of the developers via the GitHub issues board about getting it supported. To get started, have a look at the [current API implementation](https://github.com/Ultimaker/Cura/blob/master/cura/API/__init__.py).