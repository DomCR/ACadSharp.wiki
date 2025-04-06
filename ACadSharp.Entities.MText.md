# MText Class

Represents a <see cref="T:ACadSharp.Entities.MText" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityMText" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.MText" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class MText
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AlignmentPoint](ACadSharp.Entities.MText.AlignmentPoint) | X-axis direction vector(in WCS). | 
| `AttachmentPointType` | [AttachmentPoint](ACadSharp.Entities.MText.AttachmentPoint) | Attachment point | 
| `Color` | [BackgroundColor](ACadSharp.Entities.MText.BackgroundColor) | Background fill color  | 
| `BackgroundFillFlags` | [BackgroundFillFlags](ACadSharp.Entities.MText.BackgroundFillFlags) | Background fill setting | 
| `Double` | [BackgroundScale](ACadSharp.Entities.MText.BackgroundScale) | Determines how much border there is around the text. | 
| `Transparency` | [BackgroundTransparency](ACadSharp.Entities.MText.BackgroundTransparency) | Transparency of background fill color | 
| `TextColumn` | [Column](ACadSharp.Entities.MText.Column) |  | 
| `DrawingDirectionType` | [DrawingDirection](ACadSharp.Entities.MText.DrawingDirection) | Drawing direction | 
| `Double` | [Height](ACadSharp.Entities.MText.Height) | Changes the height of the object. | 
| `Double` | [HorizontalWidth](ACadSharp.Entities.MText.HorizontalWidth) | Horizontal width of the characters that make up the mtext entity.
This value will always be equal to or less than the value of group code 41  | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.MText.InsertPoint) | A 3D WCS coordinate representing the insertion or origin point. | 
| `Boolean` | [IsAnnotative](ACadSharp.Entities.MText.IsAnnotative) |  | 
| `Double` | [LineSpacing](ACadSharp.Entities.MText.LineSpacing) | Mtext line spacing factor. | 
| `LineSpacingStyleType` | [LineSpacingStyle](ACadSharp.Entities.MText.LineSpacingStyle) | Mtext line spacing style. | 
| `XYZ` | [Normal](ACadSharp.Entities.MText.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.MText.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.MText.ObjectType) |  | 
| `Double` | [RectangleHeight](ACadSharp.Entities.MText.RectangleHeight) | Reference rectangle height. | 
| `Double` | [RectangleWidth](ACadSharp.Entities.MText.RectangleWidth) | Reference rectangle width. | 
| `Double` | [Rotation](ACadSharp.Entities.MText.Rotation) | Specifies the rotation angle for the object. | 
| `TextStyle` | [Style](ACadSharp.Entities.MText.Style) | Style of this text entity. | 
| `String` | [SubclassMarker](ACadSharp.Entities.MText.SubclassMarker) |  | 
| `String` | [Value](ACadSharp.Entities.MText.Value) | Specifies the text string for the entity. | 
| `Double` | [VerticalHeight](ACadSharp.Entities.MText.VerticalHeight) | Vertical height of the mtext entity | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.MText.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.MText.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.MText.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `String[]` | [GetTextLines](ACadSharp.Entities.MText.GetTextLines) | Get the text value separated in lines. | 

