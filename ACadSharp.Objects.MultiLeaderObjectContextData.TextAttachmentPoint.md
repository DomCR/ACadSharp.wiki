# TextAttachmentPoint Property

Gets or sets a value indicating the text attachment point.

## Remarks

<para>
In the Open Design Specification this property is documented as <i>Alignment</i>, in DXF
reference as <i>Text Attachment</i>. It is not clear what the meaning of this property
is in contrast to the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextAlignment" /> property. The value seems to be always
consistent.
</para>
<para>
This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.TextAttachmentPoint" />).
Values should be equal, the value of this property is assumed to be used.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentPointType TextAttachmentPoint { get; set; }
```

### Property Value

TextAttachmentPointType

