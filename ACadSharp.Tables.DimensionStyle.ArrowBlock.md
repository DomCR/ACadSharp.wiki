# ArrowBlock Property

Gets or sets the arrowhead block displayed at the ends of dimension lines
(see DIMBLK System Variable).

## Remarks

<para>
Note: Annotative blocks cannot be used as custom arrowheads for dimensions or leaders.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public BlockRecord ArrowBlock { get; set; }
```

### Property Value

BlockRecord

## Value

A <see cref="T:ACadSharp.Tables.BlockRecord" /> that makes up an arrowhead or null if the default,
closed-filled arrowhead is to be displayed.

