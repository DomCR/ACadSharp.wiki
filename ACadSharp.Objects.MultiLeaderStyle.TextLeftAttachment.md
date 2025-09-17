# TextLeftAttachment Property

Gets or sets the Text Left Attachment Type.
This value controls the position of the connection point of the leader
attached to the left side of the text label.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextLeftAttachment" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextLeftAttachment" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
This property is only relevant if <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextAttachmentDirection" /> is
<see cref="F:ACadSharp.TextAttachmentDirectionType.Horizontal" /> and a leader attached
to the left side of the text label exists.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentType TextLeftAttachment { get; set; }
```

### Property Value

TextAttachmentType

## Value

A <see cref="T:ACadSharp.TextAttachmentType" /> having the values 0-8 
can be used ("horizontal" attachment types).

