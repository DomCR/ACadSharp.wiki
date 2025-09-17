# BlockContentConnection Property

Gets or sets a value indicating whether the multileader connects to the content-block extents
or to the content-block base point.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentConnection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.BlockContentConnection" />).
Values should be equal, the value of this property is assumed to be used.

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public BlockContentConnectionType BlockContentConnection { get; set; }
```

### Property Value

BlockContentConnectionType

