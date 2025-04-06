# MLine Class

Represents a <see cref="T:ACadSharp.Entities.MLine" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityMLine" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.MLine" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class MLine
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `MLineFlags` | [Flags](ACadSharp.Entities.MLine.Flags) | Flags. | 
| `MLineJustification` | [Justification](ACadSharp.Entities.MLine.Justification) | Justification. | 
| `XYZ` | [Normal](ACadSharp.Entities.MLine.Normal) | Extrusion direction. | 
| `String` | [ObjectName](ACadSharp.Entities.MLine.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.MLine.ObjectType) |  | 
| `Double` | [ScaleFactor](ACadSharp.Entities.MLine.ScaleFactor) | Scale factor. | 
| `XYZ` | [StartPoint](ACadSharp.Entities.MLine.StartPoint) | Start point(in WCS). | 
| `MLineStyle` | [Style](ACadSharp.Entities.MLine.Style) | MLine Style. | 
| `String` | [SubclassMarker](ACadSharp.Entities.MLine.SubclassMarker) |  | 
| `List<Vertex>` | [Vertices](ACadSharp.Entities.MLine.Vertices) | Vertices in the MLine. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.MLine.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.MLine.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.MLine.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

