# TextVerticalPosition Property

Controls the vertical position of dimension text above or below the dimension line
(see DIMTVP System Variable).

## Remarks

The <i>TextVerticalPosition</i> value is used when <see cref="P:ACadSharp.Tables.DimensionStyle.TextVerticalAlignment" />
is off. The magnitude of the vertical offset of text is the product of the text height
and <i>TextVerticalPosition</i>. Setting <i>TextVerticalPosition</i> to 1.0 is equivalent
to setting <see cref="P:ACadSharp.Tables.DimensionStyle.TextVerticalAlignment" /> to on. The dimension line splits to
accommodate the text only if the absolute value of <i>TextVerticalPosition</i> is less than 0.7.

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double TextVerticalPosition { get; set; }
```

### Property Value

Double

