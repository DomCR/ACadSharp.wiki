# Shape Class

Represents a <see cref="T:ACadSharp.Entities.Shape" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityShape" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Shape" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Shape
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [InsertionPoint](ACadSharp.Entities.Shape.InsertionPoint) | Insertion point (in WCS). | 
| `XYZ` | [Normal](ACadSharp.Entities.Shape.Normal) | Extrusion direction. | 
| `String` | [ObjectName](ACadSharp.Entities.Shape.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Shape.ObjectType) |  | 
| `Double` | [ObliqueAngle](ACadSharp.Entities.Shape.ObliqueAngle) | Oblique angle. | 
| `Double` | [RelativeXScale](ACadSharp.Entities.Shape.RelativeXScale) | Relative X scale factor. | 
| `Double` | [Rotation](ACadSharp.Entities.Shape.Rotation) | Rotation angle. | 
| `TextStyle` | [ShapeStyle](ACadSharp.Entities.Shape.ShapeStyle) | Shape name. | 
| `Double` | [Size](ACadSharp.Entities.Shape.Size) | Size. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Shape.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Shape.Thickness) | Thickness. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Shape.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Shape.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Shape.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

