# Dimension Class

Represents a <see cref="T:ACadSharp.Entities.Dimension" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityDimension" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Dimension" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public abstractclass Dimension
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `AttachmentPointType` | [AttachmentPoint](ACadSharp.Entities.Dimension.AttachmentPoint) | Attachment point. | 
| `BlockRecord` | [Block](ACadSharp.Entities.Dimension.Block) | Block that contains the entities that make up the dimension picture. | 
| `XYZ` | [DefinitionPoint](ACadSharp.Entities.Dimension.DefinitionPoint) | Definition point for the dimension line (in WCS). | 
| `DimensionType` | [Flags](ACadSharp.Entities.Dimension.Flags) | Dimension type. | 
| `Boolean` | [FlipArrow1](ACadSharp.Entities.Dimension.FlipArrow1) | Gets or sets a value indicating whether the first arrow.
is to be flipped. | 
| `Boolean` | [FlipArrow2](ACadSharp.Entities.Dimension.FlipArrow2) | Gets or sets a value indicating whether the second arrow
to be flipped. | 
| `Double` | [HorizontalDirection](ACadSharp.Entities.Dimension.HorizontalDirection) | All dimension types have an optional 51 group code, which indicates the horizontal direction for the dimension entity.The dimension entity determines the orientation of dimension text and lines for horizontal, vertical, and rotated linear dimensions
This group value is the negative of the angle between the OCS X axis and the UCS X axis. It is always in the XY plane of the OCS | 
| `XYZ` | [InsertionPoint](ACadSharp.Entities.Dimension.InsertionPoint) | Insertion point for clones of a dimension-Baseline and Continue(in OCS). | 
| `Boolean` | [IsAngular](ACadSharp.Entities.Dimension.IsAngular) | Indicates if the dimension is angular or linear. | 
| `Boolean` | [IsTextUserDefinedLocation](ACadSharp.Entities.Dimension.IsTextUserDefinedLocation) | Indicates if the dimension text has been positioned at a user-defined location rather than at the default location. | 
| `Double` | [LineSpacingFactor](ACadSharp.Entities.Dimension.LineSpacingFactor) | Dimension text-line spacing factor. | 
| `LineSpacingStyleType` | [LineSpacingStyle](ACadSharp.Entities.Dimension.LineSpacingStyle) | Dimension text line-spacing style. | 
| `Double` | [Measurement](ACadSharp.Entities.Dimension.Measurement) | Actual measurement. | 
| `XYZ` | [Normal](ACadSharp.Entities.Dimension.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `DimensionStyle` | [Style](ACadSharp.Entities.Dimension.Style) | Dimension style. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Dimension.SubclassMarker) |  | 
| `String` | [Text](ACadSharp.Entities.Dimension.Text) | Gets or sets an explicit dimension text to be displayed instead of the standard
dimension text created from the measurement in the format specified by the
dimension-style properties. | 
| `XYZ` | [TextMiddlePoint](ACadSharp.Entities.Dimension.TextMiddlePoint) | Middle point of dimension text(in OCS). | 
| `Double` | [TextRotation](ACadSharp.Entities.Dimension.TextRotation) | Rotation angle of the dimension text away from its default orientation (the direction of the dimension line). | 
| `Byte` | [Version](ACadSharp.Entities.Dimension.Version) | Version number. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Dimension.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Dimension.Clone) |  | 
| `String` | [GetMeasurementText](ACadSharp.Entities.Dimension.GetMeasurementText) | Get the measurement text from the actual <see cref="P:ACadSharp.Entities.Dimension.Measurement" /> value. | 
| `String` | [GetMeasurementText(ACadSharp.Tables.DimensionStyle)](ACadSharp.Entities.Dimension.GetMeasurementText(ACadSharp.Tables.DimensionStyle)) | Get the measurement text from the actual <see cref="P:ACadSharp.Entities.Dimension.Measurement" /> value. | 
| `Void` | [UpdateBlock](ACadSharp.Entities.Dimension.UpdateBlock) | Updates the block that represents this dimension. | 

