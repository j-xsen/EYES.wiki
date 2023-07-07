# Class MapNode

|Variable|Type|Description|
|--|--|--|
|`color`|[ColorGroup](https://github.com/j-xsen/EYES/wiki/EYES.src.utility.Color.py#class-colorgroup)|ColorGroup to select from|
|`min_x`|Integer|Left Border|
|`max_x`|Integer|Right Border|
|`min_z`|Integer|Bottom Border|
|`max_z`|Integer|Top Border|
|||Borders have a -1 to 1 range|

# Class Map

|Variable|Type|Description|
|--|--|--|
|`nodes`|List of MapNodes|MapNodes for this Map|
|`fuzz`|Integer|Amount of fuzz to apply to the MapNodes|
|`weight`|Integer|Chance of accepting fuzz|
|`name`|String|The name of the Map|
|`debug`|[Notifier](https://docs.panda3d.org/1.10/python/reference/direct.directnotify.Notifier)|The jxndbg Debugger|