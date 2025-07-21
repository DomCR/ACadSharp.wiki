# DimensionAngular3Pt Class

Represents a <see cref="T:ACadSharp.Entities.DimensionAngular3Pt" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Angular3PointDimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionAngular3Pt
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AngleVertex](ACadSharp.Entities.DimensionAngular3Pt.AngleVertex) | Definition point for diameter, radius, and angular dimensions (in WCS). | 
| `XYZ` | [FirstPoint](ACadSharp.Entities.DimensionAngular3Pt.FirstPoint) | Definition point for linear and angular dimensions (in WCS). | 
| `Double` | [Measurement](ACadSharp.Entities.DimensionAngular3Pt.Measurement) |  | 
| `String` | [ObjectName](ACadSharp.Entities.DimensionAngular3Pt.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.DimensionAngular3Pt.ObjectType) |  | 
| `XYZ` | [SecondPoint](ACadSharp.Entities.DimensionAngular3Pt.SecondPoint) | Definition point for linear and angular dimensions (in WCS) | 
| `String` | [SubclassMarker](ACadSharp.Entities.DimensionAngular3Pt.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.DimensionAngular3Pt.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.DimensionAngular3Pt.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.DimensionAngular3Pt.UpdateBlock) |  | 

