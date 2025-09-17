# TextRightAttachment Property

Gets or sets the Text Right Attachment Type.
This value controls the position of the connection point of the leader
attached to the right side of the text label.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextRightAttachment" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextRightAttachment" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
This property is only relevant if <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextAttachmentDirection" /> is
<see cref="F:ACadSharp.TextAttachmentDirectionType.Horizontal" /> and a leader attached
to the right side of the text label exists.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentType TextRightAttachment { get; set; }
```

### Property Value

TextAttachmentType

## Value

A <see cref="T:ACadSharp.TextAttachmentType" /> having the values 0-8 
can be used ("horizontal" attachment types).

