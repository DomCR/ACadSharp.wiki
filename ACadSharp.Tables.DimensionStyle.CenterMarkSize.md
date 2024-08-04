# CenterMarkSize Property

Controls drawing of circle or arc center marks and centerlines by the
DIMCENTER, DIMDIAMETER, and DIMRADIUS commands
(see DIMCEN System Variable).

## Remarks

For DIMDIAMETER and DIMRADIUS, the center mark is drawn only if you place
the dimension line outside the circle or arc.

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double CenterMarkSize { get; set; }
```

### Property Value

Double

## Value

<para>
<b>0</b>
</para><para>
No center marks or lines are drawn
</para><para>
<b>&lt;0</b>
</para><para>
Centerlines are drawn
</para><para>
<b>&gt;0</b>
</para><para>
Center marks are drawn
</para>

