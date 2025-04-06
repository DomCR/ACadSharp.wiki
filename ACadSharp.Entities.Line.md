# Line Class

Represents a <see cref="T:ACadSharp.Entities.Line" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityLine" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Line" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Line
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [EndPoint](ACadSharp.Entities.Line.EndPoint) | A 3D coordinate representing the end point of the object. | 
| `XYZ` | [Normal](ACadSharp.Entities.Line.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Line.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Line.ObjectType) |  | 
| `XYZ` | [StartPoint](ACadSharp.Entities.Line.StartPoint) | A 3D coordinate representing the start point of the object. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Line.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Line.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Line.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Line.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

