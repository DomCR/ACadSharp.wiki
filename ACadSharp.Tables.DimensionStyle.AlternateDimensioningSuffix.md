# AlternateDimensioningSuffix Property

Specifies a text prefix or suffix (or both) to the alternate dimension
measurement for all types of dimensions except angular
(see DIMAPOST System Variable).

## Remarks

<para>
For instance, if the current units are Architectural, <see cref="P:ACadSharp.Tables.DimensionStyle.AlternateUnitDimensioning" />
is on (true), <see cref="P:ACadSharp.Tables.DimensionStyle.AlternateUnitScaleFactor" /> is 25.4 (the number of millimeters per inch),
<see cref="P:ACadSharp.Tables.DimensionStyle.AlternateUnitDecimalPlaces" /> is 2, and <i>AlternateDimensioningSuffix</i> is set to "mm",
a distance of 10 units would be displayed as 10"[254.00mm].
</para>
<para>
To turn off an established prefix or suffix (or both), set it to a single period (.).
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public String AlternateDimensioningSuffix { get; set; }
```

### Property Value

String

