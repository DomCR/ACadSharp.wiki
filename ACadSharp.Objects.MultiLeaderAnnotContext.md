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
| `Double` | [ArrowheadSize](ACadSharp.Objects.MultiLeaderAnnotContext.ArrowheadSize) | Gets or sets the arrowhead size (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.Arrowhead" />)
for every leader line.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ArrowheadSize" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Color` | [BackgroundFillColor](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundFillColor) | Background fill color | 
| `Boolean` | [BackgroundFillEnabled](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundFillEnabled) | Is background fill enabled | 
| `Boolean` | [BackgroundMaskFillOn](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundMaskFillOn) | Is background mask fill on | 
| `Double` | [BackgroundScaleFactor](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundScaleFactor) | Background scale factor | 
| `Int32` | [BackgroundTransparency](ACadSharp.Objects.MultiLeaderAnnotContext.BackgroundTransparency) | Background transparency | 
| `XYZ` | [BaseDirection](ACadSharp.Objects.MultiLeaderAnnotContext.BaseDirection) | Base direction | 
| `XYZ` | [BasePoint](ACadSharp.Objects.MultiLeaderAnnotContext.BasePoint) | Base point | 
| `XYZ` | [BaseVertical](ACadSharp.Objects.MultiLeaderAnnotContext.BaseVertical) | Base vertical | 
| `BlockRecord` | [BlockContent](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContent) | Gets a <see cref="T:ACadSharp.Tables.BlockRecord" /> containing elements
to be drawn as content for the multileader. | 
| `Color` | [BlockContentColor](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentColor) | Gets or sets the block-content color.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentColor" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `BlockContentConnectionType` | [BlockContentConnection](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentConnection) | Gets or sets a value indicating whether the multileader connects to the content-block extents
or to the content-block base point.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentConnection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `XYZ` | [BlockContentLocation](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentLocation) | Gets or sets the location of the böock content of the multileader. | 
| `XYZ` | [BlockContentNormal](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentNormal) | Gets or sets the normal vector for the block content of the multileader. | 
| `Double` | [BlockContentRotation](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentRotation) | Gets or sets the rotation of the block content of the multileader. | 
| `XYZ` | [BlockContentScale](ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentScale) | Gets or sets the scale factor for block content.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentScale" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Double` | [BoundaryHeight](ACadSharp.Objects.MultiLeaderAnnotContext.BoundaryHeight) | Boundary height (DXF Reference: TextHeight)
Value seems to be always zero. | 
| `Double` | [BoundaryWidth](ACadSharp.Objects.MultiLeaderAnnotContext.BoundaryWidth) | Boundary width (DXF Reference: TextWidth)
Value seems to be always zero. | 
| `Boolean` | [ColumnFlowReversed](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnFlowReversed) | Column flow reversed | 
| `Double` | [ColumnGutter](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnGutter) | Column gutter | 
| `IList<Double>` | [ColumnSizes](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnSizes) | Get a list of column sizes | 
| `Int16` | [ColumnType](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnType) | Column type (ODA writes 0) | 
| `Double` | [ColumnWidth](ACadSharp.Objects.MultiLeaderAnnotContext.ColumnWidth) | Column width | 
| `XYZ` | [ContentBasePoint](ACadSharp.Objects.MultiLeaderAnnotContext.ContentBasePoint) | Gets or sets the content base point. This point is identical with the landing end
point of the first leader. | 
| `XYZ` | [Direction](ACadSharp.Objects.MultiLeaderAnnotContext.Direction) | Direction | 
| `FlowDirectionType` | [FlowDirection](ACadSharp.Objects.MultiLeaderAnnotContext.FlowDirection) | Gets or sets a value indicating the flow direction. | 
| `Boolean` | [HasContentsBlock](ACadSharp.Objects.MultiLeaderAnnotContext.HasContentsBlock) | Gets or sets a value indicating that the multileader has a content block. | 
| `Boolean` | [HasTextContents](ACadSharp.Objects.MultiLeaderAnnotContext.HasTextContents) | Gets or sets a value indicating that the mutileader has a text label.  | 
| `Double` | [LandingGap](ACadSharp.Objects.MultiLeaderAnnotContext.LandingGap) | Gets or sets the landing gap (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LandingGap" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LandingGap" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `IList<LeaderRoot>` | [LeaderRoots](ACadSharp.Objects.MultiLeaderAnnotContext.LeaderRoots) | Gets the list of <see cref="T:ACadSharp.Objects.MultiLeaderAnnotContext.LeaderRoot" /> objects of the multileader. | 
| `LineSpacingStyle` | [LineSpacing](ACadSharp.Objects.MultiLeaderAnnotContext.LineSpacing) | Gets or sets the line spacing style for the display of the text label. | 
| `Double` | [LineSpacingFactor](ACadSharp.Objects.MultiLeaderAnnotContext.LineSpacingFactor) | Gets or sets the line-spacing factor for the display of the text label. | 
| `Boolean` | [NormalReversed](ACadSharp.Objects.MultiLeaderAnnotContext.NormalReversed) | Is normal reversed? | 
| `String` | [ObjectName](ACadSharp.Objects.MultiLeaderAnnotContext.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.MultiLeaderAnnotContext.ObjectType) |  | 
| `Double` | [ScaleFactor](ACadSharp.Objects.MultiLeaderAnnotContext.ScaleFactor) | Gets or sets a scale factor (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.ScaleFactor" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ScaleFactor" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).
The scale factor is applied by AutoCAD. | 
| `String` | [SubclassMarker](ACadSharp.Objects.MultiLeaderAnnotContext.SubclassMarker) |  | 
| `TextAlignmentType` | [TextAlignment](ACadSharp.Objects.MultiLeaderAnnotContext.TextAlignment) | Gets or sets the text alignment, i.e. the alignment of text lines if the a multiline
text label, relative to the <see cref="!:Location" />.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextAlignment" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `TextAttachmentPointType` | [TextAttachmentPoint](ACadSharp.Objects.MultiLeaderAnnotContext.TextAttachmentPoint) | Gets or sets a value indicating the text attachment point. | 
| `TextAttachmentType` | [TextBottomAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextBottomAttachment) | Gets or sets the text bottom attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextBottomAttachment" />).
This property override the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextBottomAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Color` | [TextColor](ACadSharp.Objects.MultiLeaderAnnotContext.TextColor) | Gets or sets the color for the display of the text label | 
| `Double` | [TextHeight](ACadSharp.Objects.MultiLeaderAnnotContext.TextHeight) | Get or sets the text height for the lext label of the multileader
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextHeight" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextHeight" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Boolean` | [TextHeightAutomatic](ACadSharp.Objects.MultiLeaderAnnotContext.TextHeightAutomatic) | Is text height automatic? | 
| `String` | [TextLabel](ACadSharp.Objects.MultiLeaderAnnotContext.TextLabel) | Gets or sets a string containg the text tat is to be dispayed a s text label of the
multileader. | 
| `TextAttachmentType` | [TextLeftAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextLeftAttachment) | Gets or sets the text top attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextLeftAttachment" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextLeftAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `XYZ` | [TextLocation](ACadSharp.Objects.MultiLeaderAnnotContext.TextLocation) | Gets or sets the location of the text label of the multileader. | 
| `XYZ` | [TextNormal](ACadSharp.Objects.MultiLeaderAnnotContext.TextNormal) | Gets or sets the normal vector for the text label of the multileader. | 
| `TextAttachmentType` | [TextRightAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextRightAttachment) | Gets or sets the text top attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextRightAttachment" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextRightAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Double` | [TextRotation](ACadSharp.Objects.MultiLeaderAnnotContext.TextRotation) | Gets or sets the rotation of the text label of the multileader. | 
| `TextStyle` | [TextStyle](ACadSharp.Objects.MultiLeaderAnnotContext.TextStyle) | Gets or sets the <see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.TextStyle" /> to be used to display the text label of the
multileader.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextStyle" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `TextAttachmentType` | [TextTopAttachment](ACadSharp.Objects.MultiLeaderAnnotContext.TextTopAttachment) | Gets or sets the text top attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextTopAttachment" />).
This property override the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextTopAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Matrix4` | [TransformationMatrix](ACadSharp.Objects.MultiLeaderAnnotContext.TransformationMatrix) | Gets a array of 16 doubles containg the complete transformation
matrix. | 
| `Boolean` | [WordBreak](ACadSharp.Objects.MultiLeaderAnnotContext.WordBreak) | Word break | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Objects.MultiLeaderAnnotContext.Clone) |  | 

