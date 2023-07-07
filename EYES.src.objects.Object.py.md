# Class ObjectType (Inherits from Enum)
|Name|Value|
|--|--|
|CUBE|0|
|EYE|1|

# Class Object

|Variable|Type|Description|
|--|--|--|
|`intervals`|List of [Intervals](https://docs.panda3d.org/1.10/python/reference/direct.interval.Interval)|The intervals created by this Object|
|`sequences`|List of [Sequences](https://docs.panda3d.org/1.10/python/reference/direct.interval.MetaInterval#direct.interval.MetaInterval.Sequence)|The sequences created by this Object|
|`render`|[NodePath](https://docs.panda3d.org/1.10/python/reference/panda3d.core.NodePath)|Base of 3D scene|
|`debugger`|[Notifier](https://docs.panda3d.org/1.10/python/reference/direct.directnotify.Notifier)|The jxndbg Debugger|
|`loader`|[Loader](https://docs.panda3d.org/1.10/python/reference/direct.showbase.Loader)|The Panda3D Loader object|
|`type`|[ObjectType](https://github.com/j-xsen/EYES/wiki/EYES.src.objects.Object.py#class-object)|CUBE or EYE|
|`pos`|[LVector3](https://docs.panda3d.org/1.10/python/reference/panda3d.core.LVector3)|Position of object|
|`hpr`|[LVector3](https://docs.panda3d.org/1.10/python/reference/panda3d.core.LVector3)|Rotation of object|
|`scale`|Integer|Scale of object|
|`object_id`|Integer|Unique ID for the [WorldObjectHolder](https://github.com/j-xsen/EYES/wiki/EYES.src.objects.WorldObjectHolder.py#class-worldobjectholder) holding this|
