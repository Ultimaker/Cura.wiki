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

For the file-based approach, create a JSON file that defines your custom settings. Each file should contain a JSON structure of setting categories. You can either:
- **Use existing Cura categories** (like "support", "infill", etc.) to add settings to those sections
- **Create entirely new categories** that will appear as separate sections in Cura's settings

Each category and setting follows the same JSON structure as Cura's main settings.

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

> **⚠️ Warning**: When using dynamic settings generation, you are responsible for handling name clashes yourself. Setting names are not automatically mangled, and the `appender_type` setting is ignored. You can access your dynamically generated settings directly by their setting name without the plugin prefix.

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

        # Note: appender_type is ignored when using getAdditionalSettingDefinitions
    
    def getAdditionalSettingDefinitions(self):
        """
        Override this method to generate settings dynamically.
        Should return a dict as if parsed from JSON.
        
        WARNING: You must ensure setting names don't clash with existing settings!
        """
        return {
            "my_custom_category": {  # This creates a new settings category
                "label": "My Custom Settings",
                "children": {
                    "unique_dynamic_setting": {  # Make sure this name is unique!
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

The way you access your custom settings depends on how they were implemented:

### File-based Settings (using definition_file_paths)

Settings defined through JSON files use a specific naming convention with automatic prefixing:

**Pattern**: `_plugin__<plugin_id_lowercase>__<version_with_underscores>__<setting_name>`

**Example**: For the setting `special_setting` in the example above:
```
_plugin__mypluginthataddssettings__1_0_0__special_setting
```

### Dynamic Settings (using getAdditionalSettingDefinitions)

Settings generated dynamically can be accessed directly by their setting name without any plugin prefix:

**Example**: For the setting `unique_dynamic_setting` in the dynamic example:
```
unique_dynamic_setting
```

## Key Points

- **Plugin ID**: Must be unique and is used in the setting access pattern (file-based settings only)
- **Version**: Used in the setting access pattern with dots replaced by underscores (file-based settings only)
- **Setting Categories**: Can be existing Cura categories or entirely new categories that will appear as separate sections
- **File Path**: Use absolute paths when specifying the settings definition file location
- **Dynamic Settings**: Bypass automatic name mangling but require manual clash prevention
- **appender_type**: Only effective for file-based settings, ignored for dynamic settings

## Best Practices

1. **Use descriptive plugin IDs** to avoid conflicts with other plugins
2. **Follow semantic versioning** for your plugin versions
3. **Create new categories** for related custom settings instead of cluttering existing ones
4. **Provide clear labels and descriptions** for user-friendly settings
5. **For dynamic settings**: Use highly unique setting names to prevent clashes
6. **Test your settings** thoroughly before distribution
7. **Consider using file-based approach** for most use cases unless you need truly dynamic behavior