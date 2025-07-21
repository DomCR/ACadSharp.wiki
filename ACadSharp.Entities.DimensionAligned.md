# DimensionAligned Class

Represents a <see cref="T:ACadSharp.Entities.DimensionAligned" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.AlignedDimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionAligned
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [ExtLineRotation](ACadSharp.Entities.DimensionAligned.ExtLineRotation) | Linear dimension types with an oblique angle have an optional group code 52.
When added to the rotation angle of the linear dimension(group code 50),
it gives the angle of the extension lines | 
| `XYZ` | [FirstPoint](ACadSharp.Entities.DimensionAligned.FirstPoint) | Insertion point for clones of a dimension—Baseline and Continue (in OCS). | 
| `Double` | [Measurement](ACadSharp.Entities.DimensionAligned.Measurement) |  | 
| `String` | [ObjectName](ACadSharp.Entities.DimensionAligned.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.DimensionAligned.ObjectType) |  | 
| `Double` | [Offset](ACadSharp.Entities.DimensionAligned.Offset) | Definition point offset relative to the <see cref="P:ACadSharp.Entities.DimensionAligned.SecondPoint" />. | 
| `XYZ` | [SecondPoint](ACadSharp.Entities.DimensionAligned.SecondPoint) | Definition point for linear and angular dimensions(in WCS). | 
| `String` | [SubclassMarker](ACadSharp.Entities.DimensionAligned.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.DimensionAligned.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.DimensionAligned.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.DimensionAligned.UpdateBlock) |  | 

