# Point Class

Represents a <see cref="T:ACadSharp.Entities.Point" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityPoint" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Point" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Point
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Location](ACadSharp.Entities.Point.Location) | Point location(in WCS) | 
| `XYZ` | [Normal](ACadSharp.Entities.Point.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Point.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Point.ObjectType) |  | 
| `Double` | [Rotation](ACadSharp.Entities.Point.Rotation) | Specifies the rotation angle for the object. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Point.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Point.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Point.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Point.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

