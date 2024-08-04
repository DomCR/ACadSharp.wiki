# MinusTolerance Property

Gets or sets the minimum (or lower) tolerance limit for dimension text when
<see cref="P:ACadSharp.Tables.DimensionStyle.GenerateTolerances" /> or <see cref="P:ACadSharp.Tables.DimensionStyle.LimitsGeneration" /> is on (true).
(see DIMTM System Variable).

## Remarks

<para>
<i>MinusTolerance</i> accepts signed values. If <see cref="P:ACadSharp.Tables.DimensionStyle.GenerateTolerances" /> is on
and <see cref="P:ACadSharp.Tables.DimensionStyle.PlusTolerance" /> and <i>MinusTolerance</i> are set to the same value,
a tolerance value is drawn.
</para><para>
If <i>MinusTolerance</i> and <see cref="P:ACadSharp.Tables.DimensionStyle.PlusTolerance" /> values differ, the upper
tolerance is drawn above the lower, and a plus sign is added to the <see cref="P:ACadSharp.Tables.DimensionStyle.PlusTolerance" />
value if it is positive.
</para><para>
For <i>MinusTolerance</i>, the program uses the negative of the value you enter
(adding a minus sign if you specify a positive number and a plus sign if you specify a negative
number).
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double MinusTolerance { get; set; }
```

### Property Value

Double

