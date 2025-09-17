# TextAlignment Property

Gets or sets the text alignment, i.e. the alignment of text lines if the a multiline
text label, relative to the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextLocation" />.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextAlignment" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextAlignment" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public TextAlignmentType TextAlignment { get; set; }
```

### Property Value

TextAlignmentType

