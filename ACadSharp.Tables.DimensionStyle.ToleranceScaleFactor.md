# ToleranceScaleFactor Property

Specifies a scale factor for the text height of fractions and tolerance values relative
to the dimension text height, as set by <see cref="P:ACadSharp.Tables.DimensionStyle.TextHeight" />
(see DIMTFAC System Variable).

## Remarks

For example, if <i>ToleranceScaleFactor</i> is set to 1.0, the text height of fractions and
tolerances is the same height as the dimension text. If <i>ToleranceScaleFactor</i> is set
to 0.7500, the text height of fractions and tolerances is three-quarters the size of
dimension text.

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double ToleranceScaleFactor { get; set; }
```

### Property Value

Double

