# UnknownEntity Class

Class that holds the basic information for an unknown <see cref="T:ACadSharp.Entities.Entity" />.

## Remarks

Unknown entities may appear in the <see cref="T:ACadSharp.CadDocument" /> if the cad file contains proxies or entities not yet supported by ACadSharp.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
public class UnknownEntity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `DxfClass` | [DxfClass](ACadSharp.Entities.UnknownEntity.DxfClass) | Dxf class linked to this entity. | 
| `String` | [ObjectName](ACadSharp.Entities.UnknownEntity.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.UnknownEntity.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.UnknownEntity.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.UnknownEntity.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.UnknownEntity.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

