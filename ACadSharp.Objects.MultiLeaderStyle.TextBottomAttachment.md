# TextBottomAttachment Property

Gets or sets the text bottom attachment type.
This value controls the position of the connection point of the leader
attached to the bottom of the text label.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextBottomAttachment" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextBottomAttachment" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
This property is only relevant if <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextAttachmentDirection" /> is
<see cref="F:ACadSharp.TextAttachmentDirectionType.Vertical" /> and a leader attached
to the bottom of the text label exists.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentType TextBottomAttachment { get; set; }
```

### Property Value

TextAttachmentType

## Value

A <see cref="T:ACadSharp.TextAttachmentType" /> having the values
	9 = Center,
	10 = Underline and Center
can be used ("vertical" attachment types).

