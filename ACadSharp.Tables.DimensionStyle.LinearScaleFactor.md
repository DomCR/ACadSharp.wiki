# LinearScaleFactor Property

Sets a scale factor for linear dimension measurements
(see DIMLFAC System Variable).

## Remarks

<para>
All linear dimension distances, including radii, diameters, and coordinates, are multiplied
by this <i>LinearScaleFactor</i> before being converted to dimension text.
Positive values of <i>LinearScaleFactor</i> are applied to dimensions in both model space and
paper space; negative values are applied to paper space only.
</para><para>
<i>LinearScaleFactor</i> applies primarily to non-associative dimensions (DIMASSOC set 0 or 1).
For non-associative dimensions in paper space, <i>LinearScaleFactor</i> must be set individually
for each layout viewport to accommodate viewport scaling.
</para><para>
<i>LinearScaleFactor</i> has no effect on angular dimensions, and is not applied to the values held in
<see cref="P:ACadSharp.Tables.DimensionStyle.Rounding" />, <see cref="P:ACadSharp.Tables.DimensionStyle.MinusTolerance" />, or <see cref="P:ACadSharp.Tables.DimensionStyle.PlusTolerance" />.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double LinearScaleFactor { get; set; }
```

### Property Value

Double

