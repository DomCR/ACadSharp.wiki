# BlockContent Property

Gets a <see cref="T:ACadSharp.Tables.BlockRecord" /> containing elements
to be drawn as content for the multileader.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContent" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> class. Values
should be equal, the value <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.BlockContent" /> is
assumed to be used.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public BlockRecord BlockContent { get; set; }
```

### Property Value

BlockRecord

