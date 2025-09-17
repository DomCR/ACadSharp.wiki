# LeaderLineWeight Property

Gets or sets a value specifying the line weight to be applied to all leader lines of this
<see cref="T:ACadSharp.Entities.MultiLeader" /> (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LeaderLineWeight" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LeaderLineWeight" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.LineWeight" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.LineWeight" /> flag is set in the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public LineWeightType LeaderLineWeight { get; set; }
```

### Property Value

LineWeightType

