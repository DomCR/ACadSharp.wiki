# MultiLeaderAnnotContext Class

This class represents a subset ob the properties of the MLeaderAnnotContext
object, that are embedded into the MultiLeader entity.

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
public class MultiLeaderAnnotContext
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [ArrowheadSize](ACadSharp.Objects.MultiLeaderAnnotContext.ArrowheadSize) | Arrow head size | 
| `Color` | [BackgroundFillColor](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundFillColor) | Background fill color | 
| `Boolean` | [BackgroundFillEnabled](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundFillEnabled) | Is background fill enabled | 
| `Boolean` | [BackgroundMaskFillOn](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundMaskFillOn) | Is background mask fill on | 
| `Double` | [BackgroundScaleFactor](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundScaleFactor) | Background scale factor | 
| `Int32` | [BackgroundTransparency](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundTransparency) | Background transparency | 
| `XYZ` | [BaseDirection](ACadSharp.Objects.MultiLeaderAnnotContext.BaseDirection) | Base direction | 
| `XYZ` | [BasePoint](ACadSharp.Objects.MultiLeaderAnnotContext.BasePoint) | Base point | 
| `XYZ` | [BaseVertical](ACadSharp.Objects.MultiLeaderAnnotContext.BaseVertical) | Base vertical | 
| `BlockRecord` | [BlockContent](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContent) | Gets a <see cref="T:ACadSharp.Tables.BlockRecord" /> containing elements
to be drawn as content for the MultiLeader. | 
| `Color` | [BlockContentColor](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentColor) | Block color | 
| `BlockContentConnectionType` | [BlockContentConnection](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentConnection) | Attachment type
--&gt; MLeader.BlockContentConnectionType | 
| `XYZ` | [BlockContentLocation](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentLocation) | Location | 
| `XYZ` | [BlockContentNormal](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentNormal) |  | 
| `Double` | [BlockContentRotation](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentRotation) | Rottaion (radians) | 
| `XYZ` | [BlockContentScale](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentScale) | Scale vector | 
| `Double` | [BoundaryHeight](ACadSharp.Objects.MultiLeaderAnnotContext.BoundaryHeight) | Boundary height | 
| `Double` | [BoundaryWidth](ACadSharp.Objects.MultiLeaderAnnotContext.BoundaryWidth) | Boundary width | 
| `Boolean` | [ColumnFlowReversed](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnFlowReversed) | Column flow reversed | 
| `Double` | [ColumnGutter](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnGutter) | Column gutter | 
| `IList`1` | [ColumnSizes](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnSizes) | Get a list of column sizes | 
| `Int16` | [ColumnType](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnType) | Column type (ODA writes 0) | 
| `Double` | [ColumnWidth](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnWidth) | Column width | 
| `XYZ` | [ContentBasePoint](ACadSharp.Objects.MultiLeaderAnnotContext.ContentBasePoint) | Content base point | 
| `XYZ` | [Direction](ACadSharp.Objects.MultiLeaderAnnotContext.Direction) | Direction | 
| `FlowDirectionType` | [FlowDirection](ACadSharp.Objects.MultiLeaderAnnotContext.FlowDirection) | Flow direction | 
| `Boolean` | [HasContentsBlock](ACadSharp.Objects.MultiLeaderAnnotContext.HasContentsBlock) | Has contents block | 
| `Boolean` | [HasTextContents](ACadSharp.Objects.MultiLeaderAnnotContext.HasTextContents) | Has text contents | 
| `Double` | [LandingGap](ACadSharp.Objects.MultiLeaderAnnotContext.LandingGap) | Landing gap | 
| `IList`1` | [LeaderRoots](ACadSharp.Objects.MultiLeaderAnnotContext.LeaderRoots) | Leader Roots | 
| `LineSpacingStyle` | [LineSpacing](ACadSharp.Objects.MultiLeaderAnnotContext.LineSpacing) | Line spacing style | 
| `Double` | [LineSpacingFactor](ACadSharp.Objects.MultiLeaderAnnotContext.LineSpacingFactor) | Line spacing factor | 
| `Boolean` | [NormalReversed](ACadSharp.Objects.MultiLeaderAnnotContext.NormalReversed) | Is normal reversed? | 
| `String` | [ObjectName](ACadSharp.Objects.MultiLeaderAnnotContext.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.MultiLeaderAnnotContext.ObjectType) |  | 
| `Double` | [ScaleFactor](ACadSharp.Objects.MultiLeaderAnnotContext.ScaleFactor) | Overall scale | 
| `String` | [SubclassMarker](ACadSharp.Objects.MultiLeaderAnnotContext.SubclassMarker) |  | 
| `TextAlignmentType` | [TextAlignment](ACadSharp.Objects.MultiLeaderAnnotContext.TextAlignment) | Text align type | 
| `TextAttachmentPointType` | [TextAttachmentPoint](ACadSharp.Objects.MultiLeaderAnnotContext.TextAttachmentPoint) |  | 
| `TextAttachmentType` | [TextBottomAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextBottomAttachment) | Style bottom attachment. | 
| `Color` | [TextColor](ACadSharp.Objects.MultiLeaderAnnotContext.TextColor) | Text color | 
| `Double` | [TextHeight](ACadSharp.Objects.MultiLeaderAnnotContext.TextHeight) | Text height | 
| `Boolean` | [TextHeightAutomatic](ACadSharp.Objects.MultiLeaderAnnotContext.TextHeightAutomatic) | Is text height automatic? | 
| `String` | [TextLabel](ACadSharp.Objects.MultiLeaderAnnotContext.TextLabel) | Text label | 
| `TextAttachmentType` | [TextLeftAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextLeftAttachment) | Style left text attachment type | 
| `XYZ` | [TextLocation](ACadSharp.Objects.MultiLeaderAnnotContext.TextLocation) | Location | 
| `XYZ` | [TextNormal](ACadSharp.Objects.MultiLeaderAnnotContext.TextNormal) | Normal vector | 
| `TextAttachmentType` | [TextRightAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextRightAttachment) | Style right text attachment type | 
| `Double` | [TextRotation](ACadSharp.Objects.MultiLeaderAnnotContext.TextRotation) | Rotation (radians) | 
| `TextStyle` | [TextStyle](ACadSharp.Objects.MultiLeaderAnnotContext.TextStyle) | Text style handle (hard pointer) | 
| `TextAttachmentType` | [TextTopAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextTopAttachment) | Style top attachment. | 
| `Matrix4` | [TransformationMatrix](ACadSharp.Objects.MultiLeaderAnnotContext.TransformationMatrix) | Gets a array of 16 doubles containg the complete transformation
matrix. | 
| `Boolean` | [WordBreak](ACadSharp.Objects.MultiLeaderAnnotContext.WordBreak) | Word break | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Objects.MultiLeaderAnnotContext.Clone) |  | 

