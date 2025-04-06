# UnderlayEntity Class

Common base class for all underlay entities, like <see cref="T:ACadSharp.Entities.PdfUnderlay" />.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfSubClassAttribute
public abstractclass UnderlayEntity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Byte` | [Contrast](ACadSharp.Entities.UnderlayEntity.Contrast) | Contrast | 
| `UnderlayDefinition` | [Definition](ACadSharp.Entities.UnderlayEntity.Definition) |  | 
| `Byte` | [Fade](ACadSharp.Entities.UnderlayEntity.Fade) | Fade | 
| `UnderlayDisplayFlags` | [Flags](ACadSharp.Entities.UnderlayEntity.Flags) | Underlay display options. | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.UnderlayEntity.InsertPoint) | Insertion point(in WCS) | 
| `XYZ` | [Normal](ACadSharp.Entities.UnderlayEntity.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `Double` | [Rotation](ACadSharp.Entities.UnderlayEntity.Rotation) | Specifies the rotation angle for the object. | 
| `String` | [SubclassMarker](ACadSharp.Entities.UnderlayEntity.SubclassMarker) |  | 
| `Double` | [XScale](ACadSharp.Entities.UnderlayEntity.XScale) | X scale factor. | 
| `Double` | [YScale](ACadSharp.Entities.UnderlayEntity.YScale) | Y scale factor. | 
| `Double` | [ZScale](ACadSharp.Entities.UnderlayEntity.ZScale) | Z scale factor. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.UnderlayEntity.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.UnderlayEntity.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

