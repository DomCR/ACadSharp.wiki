# LeaderLineType Property

Gets or sets <see cref="T:ACadSharp.Tables.LineType" /> of the leader lines of this <see cref="T:ACadSharp.Entities.MultiLeader" />
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LeaderLineType" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LeaderLineType" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

The setting for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.LineType" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.LineType" /> flag is set in the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public LineType LeaderLineType { get; set; }
```

### Property Value

LineType

