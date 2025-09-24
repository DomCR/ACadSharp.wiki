# ModelerGeometry Class

Represents a <see cref="T:ACadSharp.Entities.ModelerGeometry" /> entity.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfSubClassAttribute
public abstractclass ModelerGeometry
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Point](ACadSharp.Entities.ModelerGeometry.Point) |  | 
| `List<Silhouette>` | [Silhouettes](ACadSharp.Entities.ModelerGeometry.Silhouettes) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.ModelerGeometry.SubclassMarker) |  | 
| `List<Wire>` | [Wires](ACadSharp.Entities.ModelerGeometry.Wires) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.ModelerGeometry.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.ModelerGeometry.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

