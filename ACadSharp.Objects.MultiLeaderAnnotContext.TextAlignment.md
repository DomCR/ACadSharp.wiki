# TextAlignment Property

Gets or sets the text alignment, i.e. the alignment of text lines if the a multiline
text label, relative to the <see cref="!:Location" />.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextAlignment" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

<para>
This property contains the alignment value specified in AutoCAD rather than
<see cref="P:ACadSharp.Entities.MultiLeader.TextAlignment" /> and seems always to be consistent with
<see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.TextAttachmentPoint" />.
</para>
<para>
Note that when changing this value the <see cref="!:Location" /> must be changed
accordingly.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderAnnotContext](ACadSharp.Objects.MultiLeaderAnnotContext)

**C#**

```C#
DxfCodeValueAttribute
public TextAlignmentType TextAlignment { get; set; }
```

### Property Value

TextAlignmentType

