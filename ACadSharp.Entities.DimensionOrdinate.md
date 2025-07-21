# DimensionOrdinate Class

Represents a <see cref="T:ACadSharp.Entities.DimensionOrdinate" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.OrdinateDimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionOrdinate
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [FeatureLocation](ACadSharp.Entities.DimensionOrdinate.FeatureLocation) | Definition point for linear and angular dimensions (in WCS) | 
| `Boolean` | [IsOrdinateTypeX](ACadSharp.Entities.DimensionOrdinate.IsOrdinateTypeX) | Ordinate type. If true, ordinate is X-type else is ordinate is Y-type | 
| `XYZ` | [LeaderEndpoint](ACadSharp.Entities.DimensionOrdinate.LeaderEndpoint) | Definition point for linear and angular dimensions (in WCS) | 
| `Double` | [Measurement](ACadSharp.Entities.DimensionOrdinate.Measurement) |  | 
| `String` | [ObjectName](ACadSharp.Entities.DimensionOrdinate.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.DimensionOrdinate.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.DimensionOrdinate.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.DimensionOrdinate.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.DimensionOrdinate.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.DimensionOrdinate.UpdateBlock) |  | 

