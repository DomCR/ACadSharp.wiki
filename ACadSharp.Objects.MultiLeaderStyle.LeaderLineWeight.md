# LeaderLineWeight Property

Gets or sets a value specifying the lineweight to be applied to all leader lines of the multileader.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.LeaderLineWeight" /> property when the
<see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LeaderLineWeight" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.LineWeight" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.LineWeight" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public LineWeightType LeaderLineWeight { get; set; }
```

### Property Value

LineWeightType

