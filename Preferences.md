The following manual configuration settings are available. Please check the Wiki page on [User data](https://github.com/Ultimaker/Cura/wiki/Cura-Preferences-and-Settings-Locations) to find the `$CURA_CONFIG` directory on your system.

## Backend
Link your custom CuraEngine backend by inserting the following lines in `$CURA_CONFIG/config.cfg`:

```
[backend]
location = /[path_to_the..]/CuraEngine/build/CuraEngine
```
