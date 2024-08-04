# DimArrow2 Property

Gets or sets the arrowhead for the first end of the dimension line when
<see cref="P:ACadSharp.Tables.DimensionStyle.SeparateArrowBlocks" /> is on (true)
(see DIMBLK2 System Variable).

## Remarks

<para>
Note: Annotative blocks cannot be used as custom arrowheads for dimensions or leaders.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public BlockRecord DimArrow2 { get; set; }
```

### Property Value

BlockRecord

## Value

A <see cref="T:ACadSharp.Tables.BlockRecord" /> that makes up an arrowhead or null if the default,
closed-filled arrowhead is to be displayed.

