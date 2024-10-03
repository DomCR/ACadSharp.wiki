# CadImageBase Class

Common base class for <see cref="T:ACadSharp.Entities.RasterImage" /> and <see cref="T:ACadSharp.Entities.Wipeout" />.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfSubClassAttribute
public abstractclass CadImageBase
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Byte` | [Brightness](ACadSharp.Entities.CadImageBase.Brightness) | Brightness | 
| `Int32` | [ClassVersion](ACadSharp.Entities.CadImageBase.ClassVersion) | Class version | 
| `List<XY>` | [ClipBoundaryVertices](ACadSharp.Entities.CadImageBase.ClipBoundaryVertices) | Clip boundary vertices | 
| `ClipMode` | [ClipMode](ACadSharp.Entities.CadImageBase.ClipMode) | Clipping state | 
| `Boolean` | [ClippingState](ACadSharp.Entities.CadImageBase.ClippingState) | Clipping state | 
| `ClipType` | [ClipType](ACadSharp.Entities.CadImageBase.ClipType) | Clipping boundary type | 
| `Byte` | [Contrast](ACadSharp.Entities.CadImageBase.Contrast) | Contrast | 
| `ImageDefinition` | [Definition](ACadSharp.Entities.CadImageBase.Definition) | Image definition. | 
| `Byte` | [Fade](ACadSharp.Entities.CadImageBase.Fade) | Fade | 
| `ImageDisplayFlags` | [Flags](ACadSharp.Entities.CadImageBase.Flags) | Image display properties | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.CadImageBase.InsertPoint) | Insertion point(in WCS) | 
| `XY` | [Size](ACadSharp.Entities.CadImageBase.Size) | Image size in pixels | 
| `XYZ` | [UVector](ACadSharp.Entities.CadImageBase.UVector) | U-vector of a single pixel(points along the visual bottom of the image, starting at the insertion point) (in WCS) | 
| `XYZ` | [VVector](ACadSharp.Entities.CadImageBase.VVector) | V-vector of a single pixel(points along the visual left side of the image, starting at the insertion point) (in WCS) | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Entities.CadImageBase.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.CadImageBase.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

