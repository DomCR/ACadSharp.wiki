# BlockContentScale Property

Gets or sets the scale factor for block content.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentScale" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.BlockContentScale" />).
Values should be equal, the value of this property is assumed to be used.

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public XYZ BlockContentScale { get; set; }
```

### Property Value

XYZ

