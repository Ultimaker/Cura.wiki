# General case

Model painting data is stored in a PNG image, along with the UV coordinates of the model, which are stored in the mesh data itself.

However, an image represents colors, and what we store is some different kind of information:
* Seam placement data
* Support placement data
* Extruder to be used
* ...

As we have multiple types of information (a feature), and we want to store everything in a single image. However, not every feature will be used by every print, we might want to add/remove features, and we prefer an efficient representation of data. To that end, we need to insert a "manifest" in the image metadata, that will indicate how to interpret the pixels of the image. This manifest is written using JSON format, and is designed to be extensible and retro-compatible.

The format is the following:
```
{
  "[feature]": 
  {
    "bit_index_start": [int_value],
    "bit_index_end": [int_value],
    [other_feature_specific_values]
  }
}
```

A full example of this would be:
```json
{
  "seam": 
  {
    "bit_index_start": 0,
    "bit_index_end": 1,
  }
  "support": 
  {
    "bit_index_start": 2,
    "bit_index_end": 3,
  }
  "extruder":
  {
    "bit_index_start": 4,
    "bit_index_end": 7,
  }
}
```

In this example, we will store:
* Seam painting information on 2 bits, thus up to 4 different values
* Support painting information on 2 bits, this up to 4 different values
* Extruder information on 4 bits, thus up to 16 different values (which is currently the maximum amount of extruders supported by the engine)

Each pixel can then be stored with only 8 bits, so we can optimize the storage of the image. If we ever add a new feature or need longer bits ranges, the image will be stored with 16, 24 or 32 bits per pixels as necessary. On the other hand, if then, say, the support painting data is cleared, the new image can be stored on less bits per pixel. (This too, can be done dynamically w.r.t. how many 'features' the user needs.)

The JSON data is stored in the metadata of the image, in the `Description` field.

Endian-ness and byte-ordering to be determined -- but should be the same across all OS's, since it's saved in an exchange format after all.

# Multi-material specific data
The multi-material painting also includes specific data to indicate the mapping between the values stored in the texture and the actual extruder index to be used. This way, we can easily change the main mesh extruder without having to re-write the whole texture.

Example data:
```json
{
  "extruder":
  {
    "bit_index_start": 0,
    "bit_index_end": 3,
    "extruders_mapping": [-1, 0, 1]
  }
}
```

The extra `extruders_mapping` is a list, where the index of the element is the value to be found in the texture, and the value is the actual extruder number to be used. The element at index 0 always represents "the mesh extruder", so its value is irrelevant.

In the example, we then have:
* Value `0` means "the mesh extruder", probably `2` in this case
* Value `1` means `extruder 0`
* Value `2` means `extruder 1`