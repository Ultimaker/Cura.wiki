## Overview

Cura provides a standardized way for plugin developers to add custom settings to the application using the `AdditionalSettingDefinitionsAppender` class. This approach ensures that your settings are properly integrated into Cura's settings system.

## Reference

The `AdditionalSettingDefinitionsAppender` class is part of the Uranium framework:
- **Class Reference**: [`AdditionalSettingDefinitionsAppender`](https://github.com/Ultimaker/Uranium/blob/main/UM/Settings/AdditionalSettingDefinitionsAppender.py)

## Implementation Guide

The `AdditionalSettingDefinitionsAppender` class allows plugins to append additional settings that are not defined by the main program itself. There are two main approaches to implementing custom settings:

1. **File-based approach**: Define settings in JSON files
2. **Dynamic approach**: Generate settings programmatically

### Step 1: Create the Settings Definition JSON File

For the file-based approach, create a JSON file that defines your custom settings. Each file should contain a JSON structure of setting categories that either match existing Cura categories or define new ones. Each category and setting follows the same JSON structure as Cura's main settings.

**Important**: You must populate `self.definition_file_paths` with a list of files containing your setting definitions.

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
        # This is required - you must populate definition_file_paths with your JSON files
        self.definition_file_paths = [
            Path(__file__).parent.joinpath("my_custom_settings.json").as_posix()
        ]
        
        # Optional: Set appender_type to prevent name clashes if multiple plugins 
        # of the same type exist
        # self.appender_type = "my_custom_appender"
```

#### Alternative: Dynamic Settings Generation

Instead of using JSON files, you can generate settings dynamically by overriding the `getAdditionalSettingDefinitions` method:

```python
class MyPlugin(AdditionalSettingDefinitionsAppender, PluginObject):
    def __init__(self):
        super().__init__(catalog)
        
        # Set the plugin ID and version - both are required for proper registration
        self.setPluginId("MyPluginThatAddsSettings")
        self.setVersion("1.0.0")

        # Store references to application and i18n catalog
        self._application = Application.getInstance()
        self._i18n_catalog = catalog

        # Optional: Set appender_type to prevent name clashes
        # self.appender_type = "my_custom_appender"
    
    def getAdditionalSettingDefinitions(self):
        """
        Override this method to generate settings dynamically.
        Should return a dict as if parsed from JSON.
        """
        return {
            "support": {
                "children": {
                    "dynamic_setting": {
                        "label": "Dynamic setting",
                        "description": "This setting is generated dynamically",
                        "type": "bool",
                        "default_value": False,
                        "enabled": True
                    }
                }
            }
        }
```

### Step 3: Register the Plugin

To make your plugin available to Cura, you need to register it in the `__init__.py` file of your plugin directory. Each plugin must register as either a `'setting_definitions_appender'` or `'backend_plugin'`. This file tells Cura how to load and initialize your plugin.

**Example**: `__init__.py`

```python
# Copyright (c) 2024 YourName
# 'My Plugin' is released under the terms of the AGPLv3 or higher.

from . import MyPlugin
from UM.i18n import i18nCatalog

catalog = i18nCatalog("my_custom_settings")

def getMetaData():
    return {
        "plugin": {
            "name": "My Plugin That Adds Settings",
            "author": "YourName",
            "version": "1.0.0",
            "description": "Plugin to add custom settings to Cura",
            "api": 8
        }
    }

def register(app):
    return {"setting_definitions_appender": MyPlugin.MyPlugin()}
```

**Key Registration Points:**

- **`getMetaData()`**: Provides plugin information to Cura
- **`register(app)`**: Returns a dictionary with the plugin type and instance
- **`"setting_definitions_appender"`**: The key that tells Cura this plugin adds settings
- **`MyPlugin.MyPlugin()`**: Creates an instance of your plugin class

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