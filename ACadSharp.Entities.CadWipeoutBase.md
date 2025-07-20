# CadWipeoutBase Class

Common base class for <see cref="T:ACadSharp.Entities.RasterImage" /> and <see cref="T:ACadSharp.Entities.Wipeout" />.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfSubClassAttribute
public abstractclass CadWipeoutBase
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Byte` | [Brightness](ACadSharp.Entities.CadWipeoutBase.Brightness) | Brightness | 
| `Int32` | [ClassVersion](ACadSharp.Entities.CadWipeoutBase.ClassVersion) | Class version | 
| `List<XY>` | [ClipBoundaryVertices](ACadSharp.Entities.CadWipeoutBase.ClipBoundaryVertices) | Clip boundary vertices. | 
| `ClipMode` | [ClipMode](ACadSharp.Entities.CadWipeoutBase.ClipMode) | Clipping state | 
| `Boolean` | [ClippingState](ACadSharp.Entities.CadWipeoutBase.ClippingState) | Clipping state | 
| `ClipType` | [ClipType](ACadSharp.Entities.CadWipeoutBase.ClipType) | Clipping boundary type | 
| `Byte` | [Contrast](ACadSharp.Entities.CadWipeoutBase.Contrast) | Contrast | 
| `ImageDefinition` | [Definition](ACadSharp.Entities.CadWipeoutBase.Definition) | Image definition. | 
| `Byte` | [Fade](ACadSharp.Entities.CadWipeoutBase.Fade) | Fade | 
| `ImageDisplayFlags` | [Flags](ACadSharp.Entities.CadWipeoutBase.Flags) | Image display properties. | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.CadWipeoutBase.InsertPoint) | Insertion point(in WCS) | 
| `Boolean` | [ShowImage](ACadSharp.Entities.CadWipeoutBase.ShowImage) | Add the ShowImage flag to the display flags property. | 
| `XY` | [Size](ACadSharp.Entities.CadWipeoutBase.Size) | Image size in pixels. | 
| `XYZ` | [UVector](ACadSharp.Entities.CadWipeoutBase.UVector) | U-vector of a single pixel(points along the visual bottom of the image, starting at the insertion point) (in WCS) | 
| `XYZ` | [VVector](ACadSharp.Entities.CadWipeoutBase.VVector) | V-vector of a single pixel(points along the visual left side of the image, starting at the insertion point) (in WCS) | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.CadWipeoutBase.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.CadWipeoutBase.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.CadWipeoutBase.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

