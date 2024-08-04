# TickSize Property

Specifies the size of oblique strokes drawn instead of arrowheads for linear, radius,
and diameter dimensioning
(see DIMTSZ System Variable).

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double TickSize { get; set; }
```

### Property Value

Double

## Value

<para>
<b>0</b>
</para><para>
Draws arrowheads.
</para><para>
<b>&gt;0</b>
</para><para>
Draws oblique strokes instead of arrowheads.
The size of the oblique strokes is determined by this value multiplied by the value
of <see cref="P:ACadSharp.Tables.DimensionStyle.ScaleFactor" />.
</para>

