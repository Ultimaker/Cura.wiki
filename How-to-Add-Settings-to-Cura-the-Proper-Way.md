# How to Add Settings to Cura the Proper Way

## Overview

Cura provides a standardized way for plugin developers to add custom settings to the application using the `AdditionalSettingDefinitionsAppender` class. This approach ensures that your settings are properly integrated into Cura's settings system.

## Reference

The `AdditionalSettingDefinitionsAppender` class is part of the Uranium framework:
- **Class Reference**: [`AdditionalSettingDefinitionsAppender`](https://github.com/Ultimaker/Uranium/blob/main/UM/Settings/AdditionalSettingDefinitionsAppender.py)

## Implementation Guide

This class is a way for plugins to append additional settings, not defined by/for the main program itself.
Each plugin needs to register as either a 'setting_definitions_appender' or 'backend_plugin'.
Any implementation also needs to fill 'self.definition_file_paths' with a list of files with setting definitions.
Each file should be a json list of setting categories, either matching existing names, or be a new category.
Each category and setting has the same json structure as the main settings otherwise.
It's also possible to set the 'self.appender_type', if there are many kinds of plugins to implement this, in order to prevent name-clashes.
Lastly, if setting-definitions are to be made on the fly by the plugin, override 'getAdditionalSettingDefinitions', instead of providing the files. This should then return a dict, as if parsed by json.

### Step 1: Create the Settings Definition JSON File

First, create a JSON file that defines your custom settings. The structure should match Cura's existing setting categories.

**Example**: `my_custom_settings.json`

```json
{
    "support": {
        "children": {
            "special_setting": {
                "label": "Special setting",
                "description": "This is a custom special setting that enables something",
                "type": "bool",
                "default_value": true,
                "enabled": true
            }
        }
    }
}
```

### Step 2: Implement the Plugin Class

Create your plugin class that inherits from both `AdditionalSettingDefinitionsAppender` and `PluginObject`:

```python
from pathlib import Path
from UM.Application import Application
from UM.PluginObject import PluginObject
from UM.Settings.AdditionalSettingDefinitionsAppender import AdditionalSettingDefinitionsAppender
from UM.i18n import i18nCatalog

# Initialize the internationalization catalog
catalog = i18nCatalog("my_custom_settings")

class MyPlugin(AdditionalSettingDefinitionsAppender, PluginObject):
    def __init__(self):
        super().__init__(catalog)
        
        # Set the plugin ID and version - both are required for proper registration
        self.setPluginId("MyPluginThatAddsSettings")
        self.setVersion("1.0.0")

        # Store references to application and i18n catalog
        self._application = Application.getInstance()
        self._i18n_catalog = catalog

        # Define the path to your settings JSON file
        self.definition_file_paths = [
            Path(__file__).parent.joinpath("my_custom_settings.json").as_posix()
        ]
```

## Accessing Your Custom Settings

Once your settings are added to Cura, you can access them using a specific naming convention:

**Pattern**: `_plugin__<plugin_id_lowercase>__<version_with_underscores>__<setting_name>`

**Example**: For the setting `special_setting` in the example above:
```
_plugin__mypluginthataddssettings__1_0_0__special_setting
```

## Key Points

- **Plugin ID**: Must be unique and is used in the setting access pattern
- **Version**: Used in the setting access pattern with dots replaced by underscores
- **JSON Structure**: Should follow Cura's existing setting categories and hierarchy
- **File Path**: Use absolute paths when specifying the settings definition file location

## Best Practices

1. **Use descriptive plugin IDs** to avoid conflicts with other plugins
2. **Follow semantic versioning** for your plugin versions
3. **Organize settings logically** within appropriate categories
4. **Provide clear labels and descriptions** for user-friendly settings
5. **Test your settings** thoroughly before distribution