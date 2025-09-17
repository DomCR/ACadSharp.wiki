# ArrowheadSize Property

Gests or sets the arrowhead size.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.ArrowheadSize" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ArrowheadSize" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.ArrowheadSize" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.ArrowheadSize" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double ArrowheadSize { get; set; }
```

### Property Value

Double

