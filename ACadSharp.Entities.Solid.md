# Solid Class

Represents a <see cref="T:ACadSharp.Entities.Solid" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntitySolid" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Solid" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Solid
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [FirstCorner](ACadSharp.Entities.Solid.FirstCorner) | First corner. | 
| `XYZ` | [FourthCorner](ACadSharp.Entities.Solid.FourthCorner) | Fourth corner. | 
| `XYZ` | [Normal](ACadSharp.Entities.Solid.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Solid.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Solid.ObjectType) |  | 
| `XYZ` | [SecondCorner](ACadSharp.Entities.Solid.SecondCorner) | Second corner. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Solid.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Solid.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 
| `XYZ` | [ThirdCorner](ACadSharp.Entities.Solid.ThirdCorner) | Third corner. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Solid.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Solid.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

