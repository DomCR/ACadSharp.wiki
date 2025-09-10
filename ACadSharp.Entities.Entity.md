# Entity Class

The standard class for a basic CAD entity or a graphical object.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfSubClassAttribute
public abstractclass Entity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `BookColor` | [BookColor](ACadSharp.Entities.Entity.BookColor) | Book color for this entity. | 
| `Color` | [Color](ACadSharp.Entities.Entity.Color) | The True Color object of the object. | 
| `Boolean` | [IsInvisible](ACadSharp.Entities.Entity.IsInvisible) | Specifies the visibility of an object or the application. | 
| `Layer` | [Layer](ACadSharp.Entities.Entity.Layer) | Specifies the layer for an object. | 
| `LineType` | [LineType](ACadSharp.Entities.Entity.LineType) | Linetype name (present if not BYLAYER).
The special name BYBLOCK indicates a floating linetype (optional) | 
| `Double` | [LineTypeScale](ACadSharp.Entities.Entity.LineTypeScale) | Linetype scale for this entity. | 
| `LineWeightType` | [LineWeight](ACadSharp.Entities.Entity.LineWeight) | Specifies the lineweight of an individual object or the default lineweight for the drawing. | 
| `Material` | [Material](ACadSharp.Entities.Entity.Material) | Material object (present if not BYLAYER) | 
| `String` | [SubclassMarker](ACadSharp.Entities.Entity.SubclassMarker) |  | 
| `Transparency` | [Transparency](ACadSharp.Entities.Entity.Transparency) | Transparency value. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyRotation(CSMath.XYZ, System.Double)](ACadSharp.Entities.Entity.ApplyRotation(CSMath.XYZ,_System.Double)) | Apply a rotation to this entity. | 
| `Void` | [ApplyScaling(CSMath.XYZ, CSMath.XYZ)](ACadSharp.Entities.Entity.ApplyScaling(CSMath.XYZ,_CSMath.XYZ)) | Apply a scaling transformation to this entity. | 
| `Void` | [ApplyScaling(CSMath.XYZ)](ACadSharp.Entities.Entity.ApplyScaling(CSMath.XYZ)) | Apply a scaling transformation to this entity. | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Entity.ApplyTransform(CSMath.Transform)) |  | 
| `Void` | [ApplyTranslation(CSMath.XYZ)](ACadSharp.Entities.Entity.ApplyTranslation(CSMath.XYZ)) | Apply a translation to this entity. | 
| `CadObject` | [Clone](ACadSharp.Entities.Entity.Clone) |  | 
| `Color` | [GetActiveColor](ACadSharp.Entities.Entity.GetActiveColor) | Get the active color for the entity, process the colors like <see cref="P:ACadSharp.Color.ByBlock" /> and <see cref="P:ACadSharp.Color.ByLayer" />. | 
| `LineType` | [GetActiveLineType](ACadSharp.Entities.Entity.GetActiveLineType) |  | 
| `LineWeightType` | [GetActiveLineWeightType](ACadSharp.Entities.Entity.GetActiveLineWeightType) | Get the active line weight for the entity, process the line weights like <see cref="F:ACadSharp.LineWeightType.ByBlock" /> and <see cref="F:ACadSharp.LineWeightType.ByLayer" />. | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Entity.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [MatchProperties(ACadSharp.Entities.IEntity)](ACadSharp.Entities.Entity.MatchProperties(ACadSharp.Entities.IEntity)) |  | 

