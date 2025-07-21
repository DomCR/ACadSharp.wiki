# DimensionRadius Class

Represents a <see cref="T:ACadSharp.Entities.DimensionRadius" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.RadialDimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionRadius
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AngleVertex](ACadSharp.Entities.DimensionRadius.AngleVertex) | Definition point for diameter, radius, and angular dimensions(in WCS). | 
| `Double` | [LeaderLength](ACadSharp.Entities.DimensionRadius.LeaderLength) | Leader length for radius and diameter dimensions. | 
| `Double` | [Measurement](ACadSharp.Entities.DimensionRadius.Measurement) |  | 
| `String` | [ObjectName](ACadSharp.Entities.DimensionRadius.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.DimensionRadius.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.DimensionRadius.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.DimensionRadius.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.DimensionRadius.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.DimensionRadius.UpdateBlock) |  | 

