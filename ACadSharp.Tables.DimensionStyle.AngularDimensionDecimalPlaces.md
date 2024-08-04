# AngularDimensionDecimalPlaces Property

Controls the number of precision places displayed in angular dimensions
(see DIMADEC System Variable).

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Int16 AngularDimensionDecimalPlaces { get; set; }
```

### Property Value

Int16

## Value

<para>
<b>-1</b>: Angular dimensions display the number of decimal places specified by
the <see cref="P:ACadSharp.Tables.DimensionStyle.DecimalPlaces" /> property
</para>
<para>
<b>0-8</b>: Specifies the number of decimal places displayed in angular dimensions
(independent of the value of the <see cref="P:ACadSharp.Tables.DimensionStyle.DecimalPlaces" /> property).
</para>

