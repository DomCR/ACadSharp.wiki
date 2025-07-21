# DimensionAngular2Line Class

Represents a <see cref="T:ACadSharp.Entities.DimensionAngular2Line" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Angular2LineDimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionAngular2Line
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AngleVertex](ACadSharp.Entities.DimensionAngular2Line.AngleVertex) | Definition point for diameter, radius, and angular dimensions (in WCS). | 
| `XYZ` | [Center](ACadSharp.Entities.DimensionAngular2Line.Center) | Gets the center point of the measured arc. | 
| `XYZ` | [DimensionArc](ACadSharp.Entities.DimensionAngular2Line.DimensionArc) | Point defining dimension arc for angular dimensions (in OCS). | 
| `XYZ` | [FirstPoint](ACadSharp.Entities.DimensionAngular2Line.FirstPoint) | Definition point for linear and angular dimensions (in WCS). | 
| `Double` | [Measurement](ACadSharp.Entities.DimensionAngular2Line.Measurement) |  | 
| `String` | [ObjectName](ACadSharp.Entities.DimensionAngular2Line.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.DimensionAngular2Line.ObjectType) |  | 
| `Double` | [Offset](ACadSharp.Entities.DimensionAngular2Line.Offset) | Definition point offset relative to the <see cref="P:ACadSharp.Entities.DimensionAngular2Line.Center" />. | 
| `XYZ` | [SecondPoint](ACadSharp.Entities.DimensionAngular2Line.SecondPoint) | Definition point for linear and angular dimensions (in WCS). | 
| `String` | [SubclassMarker](ACadSharp.Entities.DimensionAngular2Line.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.DimensionAngular2Line.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.DimensionAngular2Line.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.DimensionAngular2Line.UpdateBlock) |  | 

