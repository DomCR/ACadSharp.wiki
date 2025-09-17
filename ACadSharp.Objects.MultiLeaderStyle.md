# MultiLeaderStyle Class

Represents a <see cref="T:ACadSharp.Objects.MultiLeaderStyle" /> object.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectMLeaderStyle" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.MLeaderStyle" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class MultiLeaderStyle
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [AlignSpace](ACadSharp.Objects.MultiLeaderStyle.AlignSpace) | Align Space | 
| `BlockRecord` | [Arrowhead](ACadSharp.Objects.MultiLeaderStyle.Arrowhead) | Gets or sets a <see cref="T:ACadSharp.Tables.BlockRecord" /> representing the arrowhead
to be displayed with every leader line. | 
| `Double` | [ArrowheadSize](ACadSharp.Objects.MultiLeaderStyle.ArrowheadSize) | Gests or sets the arrowhead size. | 
| `BlockRecord` | [BlockContent](ACadSharp.Objects.MultiLeaderStyle.BlockContent) | Gets a <see cref="T:ACadSharp.Tables.BlockRecord" /> containing elements
to be drawn as content for the multileader. | 
| `Color` | [BlockContentColor](ACadSharp.Objects.MultiLeaderStyle.BlockContentColor) | Gets or sets the block-content color. | 
| `BlockContentConnectionType` | [BlockContentConnection](ACadSharp.Objects.MultiLeaderStyle.BlockContentConnection) | Gets or sets a value indicating whether the multileader connects to the content-block extents
or to the content-block base point. | 
| `Double` | [BlockContentRotation](ACadSharp.Objects.MultiLeaderStyle.BlockContentRotation) | Gets or sets the block content rotation. | 
| `XYZ` | [BlockContentScale](ACadSharp.Objects.MultiLeaderStyle.BlockContentScale) | Gets or sets the scale factor for block content. | 
| `Double` | [BreakGapSize](ACadSharp.Objects.MultiLeaderStyle.BreakGapSize) | Break Gap Size | 
| `LeaderContentType` | [ContentType](ACadSharp.Objects.MultiLeaderStyle.ContentType) | Gets or sets a value indicating the content type for the multileader. | 
| `String` | [DefaultTextContents](ACadSharp.Objects.MultiLeaderStyle.DefaultTextContents) | Gests or sets a default text that is to be set when a mutileader is being created
with this <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />. | 
| `String` | [Description](ACadSharp.Objects.MultiLeaderStyle.Description) | Gets or sets a text containing the description of this <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />. | 
| `Boolean` | [EnableBlockContentRotation](ACadSharp.Objects.MultiLeaderStyle.EnableBlockContentRotation) | Gets or sets a value indicating whether rotation of the block content is enabled. | 
| `Boolean` | [EnableBlockContentScale](ACadSharp.Objects.MultiLeaderStyle.EnableBlockContentScale) | Gets or sets a value indicating whether scaling of the block content is enabled. | 
| `Boolean` | [EnableDogleg](ACadSharp.Objects.MultiLeaderStyle.EnableDogleg) | Gets or sets a value indicating that leader lines are to be drawn with a dogleg. | 
| `Boolean` | [EnableLanding](ACadSharp.Objects.MultiLeaderStyle.EnableLanding) | Gets or sets a value indicating whether landing is enabled. | 
| `Double` | [FirstSegmentAngleConstraint](ACadSharp.Objects.MultiLeaderStyle.FirstSegmentAngleConstraint) | Gets or sets a snap angle value for the first leader segment when a leader line
is being created for the mutileader. | 
| `Boolean` | [IsAnnotative](ACadSharp.Objects.MultiLeaderStyle.IsAnnotative) | Is Annotative | 
| `Double` | [LandingDistance](ACadSharp.Objects.MultiLeaderStyle.LandingDistance) | Gets or sets the landing distance, i.e. the length of the dogleg. | 
| `Double` | [LandingGap](ACadSharp.Objects.MultiLeaderStyle.LandingGap) | Gets or sets the landing gap. This is the distance between the leader end point or, if present,
the end of the dogleg and the text label or the content block. | 
| `LeaderDrawOrderType` | [LeaderDrawOrder](ACadSharp.Objects.MultiLeaderStyle.LeaderDrawOrder) | DrawLeaderOrder Type | 
| `LineType` | [LeaderLineType](ACadSharp.Objects.MultiLeaderStyle.LeaderLineType) | Gets or sets a <see cref="T:ACadSharp.Tables.LineType" /> object specifying line-type properties for the
musltileader. This setting applies for all leader lines of the multileader. | 
| `LineWeightType` | [LeaderLineWeight](ACadSharp.Objects.MultiLeaderStyle.LeaderLineWeight) | Gets or sets a value specifying the lineweight to be applied to all leader lines of the multileader. | 
| `Color` | [LineColor](ACadSharp.Objects.MultiLeaderStyle.LineColor) | Gets or sets color to be applied all leader lines of the multileader. | 
| `Int32` | [MaxLeaderSegmentsPoints](ACadSharp.Objects.MultiLeaderStyle.MaxLeaderSegmentsPoints) | Gets or sets the max number of segments when a new leader is being created for a multileader. | 
| `MultiLeaderDrawOrderType` | [MultiLeaderDrawOrder](ACadSharp.Objects.MultiLeaderStyle.MultiLeaderDrawOrder) | DrawMLeaderOrder Type | 
| `String` | [ObjectName](ACadSharp.Objects.MultiLeaderStyle.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.MultiLeaderStyle.ObjectType) |  | 
| `Boolean` | [OverwritePropertyValue](ACadSharp.Objects.MultiLeaderStyle.OverwritePropertyValue) | Overwrite Property Value | 
| `MultiLeaderPathType` | [PathType](ACadSharp.Objects.MultiLeaderStyle.PathType) | Gets or sets a value indicating whether leaders are to be displayed as polyline,
a spline curve or invisible. This setting applies for all leader lines of the
multileader. | 
| `Double` | [ScaleFactor](ACadSharp.Objects.MultiLeaderStyle.ScaleFactor) | Gets or sets the scale factor for the <see cref="P:ACadSharp.Objects.MultiLeaderStyle.ArrowheadSize" />, <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LandingDistance" />,
<see cref="P:ACadSharp.Objects.MultiLeaderStyle.LandingGap" />, <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextHeight" />, and the elements of <see cref="P:ACadSharp.Objects.MultiLeaderStyle.BlockContentScale" />. | 
| `Double` | [SecondSegmentAngleConstraint](ACadSharp.Objects.MultiLeaderStyle.SecondSegmentAngleConstraint) | Gets or sets a snap angle value for the second leader segment when a leader line
is being created for the mutileader. | 
| `String` | [SubclassMarker](ACadSharp.Objects.MultiLeaderStyle.SubclassMarker) |  | 
| `Boolean` | [TextAlignAlwaysLeft](ACadSharp.Objects.MultiLeaderStyle.TextAlignAlwaysLeft) | Text Align Always Left | 
| `TextAlignmentType` | [TextAlignment](ACadSharp.Objects.MultiLeaderStyle.TextAlignment) | Gets or sets the text alignment, i.e. the alignment of text lines if the a multiline
text label, relative to the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextLocation" />. | 
| `TextAngleType` | [TextAngle](ACadSharp.Objects.MultiLeaderStyle.TextAngle) | Gets or sets a value indicating the text angle. | 
| `TextAttachmentDirectionType` | [TextAttachmentDirection](ACadSharp.Objects.MultiLeaderStyle.TextAttachmentDirection) | Gets or sets the Text attachment direction for text or block contents, rename?
This property defines whether the leaders attach to the left/right of the content block/text,
or attach to the top/bottom. | 
| `TextAttachmentType` | [TextBottomAttachment](ACadSharp.Objects.MultiLeaderStyle.TextBottomAttachment) | Gets or sets the text bottom attachment type.
This value controls the position of the connection point of the leader
attached to the bottom of the text label. | 
| `Color` | [TextColor](ACadSharp.Objects.MultiLeaderStyle.TextColor) | Gest or sets the color for the text label of the multileader. | 
| `Boolean` | [TextFrame](ACadSharp.Objects.MultiLeaderStyle.TextFrame) | Gets or sets a value indicating that the text label is to be drawn with a frame. | 
| `Double` | [TextHeight](ACadSharp.Objects.MultiLeaderStyle.TextHeight) | Gets or sets the text height for the text label of the multileader. | 
| `TextAttachmentType` | [TextLeftAttachment](ACadSharp.Objects.MultiLeaderStyle.TextLeftAttachment) | Gets or sets the Text Left Attachment Type.
This value controls the position of the connection point of the leader
attached to the left side of the text label. | 
| `TextAttachmentType` | [TextRightAttachment](ACadSharp.Objects.MultiLeaderStyle.TextRightAttachment) | Gets or sets the Text Right Attachment Type.
This value controls the position of the connection point of the leader
attached to the right side of the text label. | 
| `TextStyle` | [TextStyle](ACadSharp.Objects.MultiLeaderStyle.TextStyle) | Gets or sets the <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextStyle" /> to be used to display the text label of the
multileader. | 
| `TextAttachmentType` | [TextTopAttachment](ACadSharp.Objects.MultiLeaderStyle.TextTopAttachment) | Gets or sets the text top attachment type.
This value controls the position of the connection point of the leader
attached to the top of the text label. | 
| `Boolean` | [UnknownFlag298](ACadSharp.Objects.MultiLeaderStyle.UnknownFlag298) | Undocumented in ODS and DXF-ref boolean, found in DXF | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Objects.MultiLeaderStyle.Clone) |  | 

