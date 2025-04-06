# TextEntity Class

Represents a <see cref="T:ACadSharp.Entities.TextEntity" />

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityText" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Text" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class TextEntity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AlignmentPoint](ACadSharp.Entities.TextEntity.AlignmentPoint) | Second alignment point (in OCS) | 
| `Double` | [Height](ACadSharp.Entities.TextEntity.Height) | Changes the height of the object. | 
| `TextHorizontalAlignment` | [HorizontalAlignment](ACadSharp.Entities.TextEntity.HorizontalAlignment) | Horizontal text justification type. | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.TextEntity.InsertPoint) | First alignment point(in OCS) | 
| `TextMirrorFlag` | [Mirror](ACadSharp.Entities.TextEntity.Mirror) | Mirror flags. | 
| `XYZ` | [Normal](ACadSharp.Entities.TextEntity.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.TextEntity.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.TextEntity.ObjectType) |  | 
| `Double` | [ObliqueAngle](ACadSharp.Entities.TextEntity.ObliqueAngle) | Specifies the oblique angle of the object. | 
| `Double` | [Rotation](ACadSharp.Entities.TextEntity.Rotation) | Specifies the rotation angle for the object. | 
| `TextStyle` | [Style](ACadSharp.Entities.TextEntity.Style) | Style of this text entity. | 
| `String` | [SubclassMarker](ACadSharp.Entities.TextEntity.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.TextEntity.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 
| `String` | [Value](ACadSharp.Entities.TextEntity.Value) | Specifies the text string for the entity. | 
| `TextVerticalAlignmentType` | [VerticalAlignment](ACadSharp.Entities.TextEntity.VerticalAlignment) | Vertical text justification type. | 
| `Double` | [WidthFactor](ACadSharp.Entities.TextEntity.WidthFactor) | Relative X scale factor—widt | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.TextEntity.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.TextEntity.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.TextEntity.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

