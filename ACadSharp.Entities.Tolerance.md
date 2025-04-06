# Tolerance Class

Represents a <see cref="T:ACadSharp.Entities.Tolerance" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityTolerance" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Tolerance" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Tolerance
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Direction](ACadSharp.Entities.Tolerance.Direction) | X-axis direction vector (in WCS) | 
| `XYZ` | [InsertionPoint](ACadSharp.Entities.Tolerance.InsertionPoint) | Insertion point (in WCS) | 
| `XYZ` | [Normal](ACadSharp.Entities.Tolerance.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Tolerance.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Tolerance.ObjectType) |  | 
| `DimensionStyle` | [Style](ACadSharp.Entities.Tolerance.Style) | Dimension style | 
| `String` | [SubclassMarker](ACadSharp.Entities.Tolerance.SubclassMarker) |  | 
| `String` | [Text](ACadSharp.Entities.Tolerance.Text) | Visual representation of the tolerance | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Tolerance.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Tolerance.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

