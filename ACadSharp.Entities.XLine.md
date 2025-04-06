# XLine Class

Represents a <see cref="T:ACadSharp.Entities.XLine" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityXline" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.XLine" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class XLine
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Direction](ACadSharp.Entities.XLine.Direction) | Unit direction vector(in WCS). | 
| `XYZ` | [FirstPoint](ACadSharp.Entities.XLine.FirstPoint) | First point(in WCS). | 
| `String` | [ObjectName](ACadSharp.Entities.XLine.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.XLine.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.XLine.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.XLine.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.XLine.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

