# Rounding Property

Rounds all dimensioning distances to the specified value
(see DIMRND System Variable).

## Remarks

<para>
For instance, if <i>Rounding</i> is set to 0.25, all distances round
to the nearest 0.25 unit. If you set the value to 1.0, all distances round to the
nearest integer.
</para><para>
Note that the number of digits edited after the decimal point depends on the
precision set by <see cref="P:ACadSharp.Tables.DimensionStyle.DecimalPlaces" />.
</para><para>
This  does not apply to angular dimensions.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double Rounding { get; set; }
```

### Property Value

Double

