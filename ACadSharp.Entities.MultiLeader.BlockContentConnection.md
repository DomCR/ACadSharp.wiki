# BlockContentConnection Property

Gets or sets a value indicating whether the multileader connects to the content-block extents
or to the content-block base point
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentConnection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> class. Values
should be equal, the value <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.BlockContentConnection" /> is
assumed to be used.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public BlockContentConnectionType BlockContentConnection { get; set; }
```

### Property Value

BlockContentConnectionType

