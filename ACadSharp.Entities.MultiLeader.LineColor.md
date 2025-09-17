# LineColor Property

Gets or sets color of the leader lines of this <see cref="T:ACadSharp.Entities.MultiLeader" />
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LineColor" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LineColor" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.LineColor" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.LineColor" /> flag is set in the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public Color LineColor { get; set; }
```

### Property Value

Color

