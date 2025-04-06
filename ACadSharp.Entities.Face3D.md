# Face3D Class

Represents a <see cref="T:ACadSharp.Entities.Face3D" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.Entity3DFace" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Face3d" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Face3D
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [FirstCorner](ACadSharp.Entities.Face3D.FirstCorner) | First corner(in WCS). | 
| `InvisibleEdgeFlags` | [Flags](ACadSharp.Entities.Face3D.Flags) | Invisible edge flags. | 
| `XYZ` | [FourthCorner](ACadSharp.Entities.Face3D.FourthCorner) | Fourth corner(in WCS). | 
| `String` | [ObjectName](ACadSharp.Entities.Face3D.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Face3D.ObjectType) |  | 
| `XYZ` | [SecondCorner](ACadSharp.Entities.Face3D.SecondCorner) | Second corner(in WCS). | 
| `String` | [SubclassMarker](ACadSharp.Entities.Face3D.SubclassMarker) |  | 
| `XYZ` | [ThirdCorner](ACadSharp.Entities.Face3D.ThirdCorner) | Third corner(in WCS). | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Face3D.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Face3D.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

