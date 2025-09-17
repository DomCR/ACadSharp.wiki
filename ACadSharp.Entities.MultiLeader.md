# MultiLeader Class

Represents a <see cref="T:ACadSharp.Entities.MultiLeader" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityMultiLeader" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.MultiLeader" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class MultiLeader
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `BlockRecord` | [Arrowhead](ACadSharp.Entities.MultiLeader.Arrowhead) | Gets or sets a <see cref="T:ACadSharp.Tables.BlockRecord" /> representing the arrowhead
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.Arrowhead" />) to be displayed with every leader line.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.Arrowhead" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Double` | [ArrowheadSize](ACadSharp.Entities.MultiLeader.ArrowheadSize) | Gets or sets the arrowhead size (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.Arrowhead" />)
for every leader line
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ArrowheadSize" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `IList<BlockAttribute>` | [BlockAttributes](ACadSharp.Entities.MultiLeader.BlockAttributes) |  | 
| `BlockRecord` | [BlockContent](ACadSharp.Entities.MultiLeader.BlockContent) | Gets a <see cref="T:ACadSharp.Tables.BlockRecord" /> containing elements
to be drawn as content for the multileader.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContent" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Color` | [BlockContentColor](ACadSharp.Entities.MultiLeader.BlockContentColor) | Gets or sets the block-content color.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentColor" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `BlockContentConnectionType` | [BlockContentConnection](ACadSharp.Entities.MultiLeader.BlockContentConnection) | Gets or sets a value indicating whether the multileader connects to the content-block extents
or to the content-block base point
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentConnection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Double` | [BlockContentRotation](ACadSharp.Entities.MultiLeader.BlockContentRotation) | Gets or sets the rotation of the block content of the multileader. | 
| `XYZ` | [BlockContentScale](ACadSharp.Entities.MultiLeader.BlockContentScale) | Gets or sets the scale factor for block content.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentScale" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `LeaderContentType` | [ContentType](ACadSharp.Entities.MultiLeader.ContentType) | Gets or sets a value indicating whether the content of this <see cref="T:ACadSharp.Entities.MultiLeader" />
is a text label, a content block, or a tolerance. | 
| `MultiLeaderObjectContextData` | [ContextData](ACadSharp.Entities.MultiLeader.ContextData) | Gets the embedded <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> object
contains the multileader content (block/text) and the leaders. | 
| `Boolean` | [EnableAnnotationScale](ACadSharp.Entities.MultiLeader.EnableAnnotationScale) | Enable Annotation Scale | 
| `Boolean` | [EnableDogleg](ACadSharp.Entities.MultiLeader.EnableDogleg) | Gets or sets a value indicating that leader lines of this <see cref="T:ACadSharp.Entities.MultiLeader" />
are to be drawn with a dogleg (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.EnableDogleg" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.EnableDogleg" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Boolean` | [EnableLanding](ACadSharp.Entities.MultiLeader.EnableLanding) | Gets or sets a value indicating whether landing is enabled.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.EnableLanding" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Boolean` | [ExtendedToText](ACadSharp.Entities.MultiLeader.ExtendedToText) | Leader extended to text | 
| `Double` | [LandingDistance](ACadSharp.Entities.MultiLeader.LandingDistance) | Gets or sets the landing distance, i.e. the length of the dogleg, for this <see cref="T:ACadSharp.Entities.MultiLeader" />.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LandingDistance" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `LineType` | [LeaderLineType](ACadSharp.Entities.MultiLeader.LeaderLineType) | Gets or sets <see cref="T:ACadSharp.Tables.LineType" /> of the leader lines of this <see cref="T:ACadSharp.Entities.MultiLeader" />
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LeaderLineType" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LeaderLineType" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `LineWeightType` | [LeaderLineWeight](ACadSharp.Entities.MultiLeader.LeaderLineWeight) | Gets or sets a value specifying the line weight to be applied to all leader lines of this
<see cref="T:ACadSharp.Entities.MultiLeader" /> (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LeaderLineWeight" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LeaderLineWeight" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `Color` | [LineColor](ACadSharp.Entities.MultiLeader.LineColor) | Gets or sets color of the leader lines of this <see cref="T:ACadSharp.Entities.MultiLeader" />
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LineColor" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LineColor" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `String` | [ObjectName](ACadSharp.Entities.MultiLeader.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.MultiLeader.ObjectType) |  | 
| `MultiLeaderPathType` | [PathType](ACadSharp.Entities.MultiLeader.PathType) | Gets or sets a value indicating the path type of this <see cref="T:ACadSharp.Entities.MultiLeader" />
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.PathType" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.PathType" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `MultiLeaderPropertyOverrideFlags` | [PropertyOverrideFlags](ACadSharp.Entities.MultiLeader.PropertyOverrideFlags) | Gets or sets a value containing a list of flags indicating which multileader
properties specified by the associated <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
are to be overridden by properties specified by this <see cref="T:ACadSharp.Entities.MultiLeader" />
or the attached <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" />. | 
| `Double` | [ScaleFactor](ACadSharp.Entities.MultiLeader.ScaleFactor) | Gets or sets a scale factor (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.ScaleFactor" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ScaleFactor" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).
The scale factor is applied by AutoCAD. | 
| `MultiLeaderStyle` | [Style](ACadSharp.Entities.MultiLeader.Style) | Gets a <see cref="T:ACadSharp.Objects.MultiLeaderStyle" /> providing reusable style information
for this <see cref="T:ACadSharp.Entities.MultiLeader" />. | 
| `String` | [SubclassMarker](ACadSharp.Entities.MultiLeader.SubclassMarker) |  | 
| `Int16` | [TextAligninIPE](ACadSharp.Entities.MultiLeader.TextAligninIPE) | Text Align in IPE (meaning unknown) | 
| `TextAlignmentType` | [TextAlignment](ACadSharp.Entities.MultiLeader.TextAlignment) | Gets or sets the text alignement type. | 
| `TextAngleType` | [TextAngle](ACadSharp.Entities.MultiLeader.TextAngle) | Gets or sets a value indicating the text angle.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextAngle" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `TextAttachmentDirectionType` | [TextAttachmentDirection](ACadSharp.Entities.MultiLeader.TextAttachmentDirection) | Gets or sets the Text attachment direction for text or block contents.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextAttachmentDirection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `TextAttachmentPointType` | [TextAttachmentPoint](ACadSharp.Entities.MultiLeader.TextAttachmentPoint) | Gets or sets a value indicating the text attachment point. | 
| `TextAttachmentType` | [TextBottomAttachment](ACadSharp.Entities.MultiLeader.TextBottomAttachment) | Gets or sets the text bottom attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextBottomAttachment" />).
This property override the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextBottomAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Color` | [TextColor](ACadSharp.Entities.MultiLeader.TextColor) | Gets or sets the color for the display of the text label.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextColor" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `Boolean` | [TextDirectionNegative](ACadSharp.Entities.MultiLeader.TextDirectionNegative) | Text Direction Negative | 
| `Boolean` | [TextFrame](ACadSharp.Entities.MultiLeader.TextFrame) | Gets or sets a value indicating that the text label is to be drawn with a frame.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextFrame" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `TextAttachmentType` | [TextLeftAttachment](ACadSharp.Entities.MultiLeader.TextLeftAttachment) | Gets or sets the text left attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextLeftAttachment" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextLeftAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `TextAttachmentType` | [TextRightAttachment](ACadSharp.Entities.MultiLeader.TextRightAttachment) | Gets or sets the text right attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextRightAttachment" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextRightAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 
| `TextStyle` | [TextStyle](ACadSharp.Entities.MultiLeader.TextStyle) | Gets or sets the <see cref="P:ACadSharp.Entities.MultiLeader.TextStyle" /> to be used to display the text label of this
<see cref="T:ACadSharp.Entities.MultiLeader" />.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextStyle" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property. | 
| `TextAttachmentType` | [TextTopAttachment](ACadSharp.Entities.MultiLeader.TextTopAttachment) | Gets or sets the text top attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextTopAttachment" />).
This property override the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextTopAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property). | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.MultiLeader.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.MultiLeader.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.MultiLeader.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

