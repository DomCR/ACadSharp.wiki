# TextAttachmentPoint Property

Gets or sets a value indicating the text attachment point.

## Remarks

<para>
The Open Design Specification for DWG files documents this property as <i>Justification</i>,
the DXF reference as <i>Text Attachments point</i>.
</para>
<para>
This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.TextAttachmentPoint" />).
The <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextAttachmentPoint" /> property always has the same value
and seems to have the respective value as <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextAlignment" />.
The <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextAttachmentPoint" /> property is to be used.
</para>

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentPointType TextAttachmentPoint { get; set; }
```

### Property Value

TextAttachmentPointType

