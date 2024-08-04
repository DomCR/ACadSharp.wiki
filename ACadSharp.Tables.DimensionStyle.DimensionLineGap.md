# DimensionLineGap Property

Gets or sets the distance around the dimension text when the dimension line breaks to
accommodate dimension text
(see DIMGAP System Variable).

## Remarks

<para>
Also sets the gap between annotation and a hook line created with the LEADER command.
If you enter a negative value, <i>DimensionLineGap</i> places a box around the dimension text.
</para><para>
The value of <i>DimensionLineGap</i> is also used as the minimum length of each segment
of the dimension line. To locate the components of a linear dimension within the extension
lines, enough space must be available for both arrowheads (2 x <see cref="P:ACadSharp.Tables.DimensionStyle.ArrowSize" />),
both dimension line segments (2 x <i>DimensionLineGap</i>), a gap on either side of the
dimension text (another 2 x <i>DimensionLineGap</i>), and the length of the dimension text,
which depends on its size and number of decimal places displayed.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double DimensionLineGap { get; set; }
```

### Property Value

Double

