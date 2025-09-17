# TextAttachmentDirection Property

Gets or sets the Text attachment direction for text or block contents, rename?
This property defines whether the leaders attach to the left/right of the content block/text,
or attach to the top/bottom.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.TextAttachmentDirection" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextAttachmentDirection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderRoot.TextAttachmentDirection" /> property when the
<see cref="!:LeaderLinePropertOverrideFlags.TextAttachmentDirection" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentDirectionType TextAttachmentDirection { get; set; }
```

### Property Value

TextAttachmentDirectionType

## Value

A <see cref="T:ACadSharp.TextAttachmentDirectionType" />.

