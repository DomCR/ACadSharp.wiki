# LeaderLineType Property

Gets or sets a <see cref="T:ACadSharp.Tables.LineType" /> object specifying line-type properties for the
musltileader. This setting applies for all leader lines of the multileader.

## Remarks

<para>
This setting can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.LeaderLineType" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LeaderLineType" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The setting for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.LineType" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.LineType" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public LineType LeaderLineType { get; set; }
```

### Property Value

LineType

