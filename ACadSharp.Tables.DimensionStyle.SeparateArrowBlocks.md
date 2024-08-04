# SeparateArrowBlocks Property

Controls the display of dimension line arrowhead blocks
(see DIMSAH System Variable).

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Boolean SeparateArrowBlocks { get; set; }
```

### Property Value

Boolean

## Value

<b>true</b> if arrowhead blocks set by <see cref="P:ACadSharp.Tables.DimensionStyle.DimArrow1" /> and <see cref="P:ACadSharp.Tables.DimensionStyle.DimArrow2" />
shall be used;
<b>false</b> if arrowhead block set by <see cref="P:ACadSharp.Tables.DimensionStyle.ArrowBlock" /> shall be used.

