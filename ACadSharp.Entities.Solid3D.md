# Solid3D Class

Represents a <see cref="T:ACadSharp.Entities.Solid" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.Entity3DSolid" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.ModelerGeometry" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Solid3D
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [ObjectName](ACadSharp.Entities.Solid3D.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Solid3D.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.Solid3D.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Solid3D.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Solid3D.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

