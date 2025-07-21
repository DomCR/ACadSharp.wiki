# DimensionDiameter Class

Represents a <see cref="T:ACadSharp.Entities.DimensionDiameter" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.DiametricDimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionDiameter
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AngleVertex](ACadSharp.Entities.DimensionDiameter.AngleVertex) | Definition point for diameter, radius, and angular dimensions(in WCS). | 
| `XYZ` | [Center](ACadSharp.Entities.DimensionDiameter.Center) | Gets the center point of the measured arc. | 
| `Double` | [LeaderLength](ACadSharp.Entities.DimensionDiameter.LeaderLength) | Leader length for radius and diameter dimensions. | 
| `Double` | [Measurement](ACadSharp.Entities.DimensionDiameter.Measurement) |  | 
| `String` | [ObjectName](ACadSharp.Entities.DimensionDiameter.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.DimensionDiameter.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.DimensionDiameter.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.DimensionDiameter.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.DimensionDiameter.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.DimensionDiameter.UpdateBlock) |  | 

