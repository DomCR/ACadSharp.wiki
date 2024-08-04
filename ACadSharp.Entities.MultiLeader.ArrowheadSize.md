# ArrowheadSize Property

Gests or sets the arrowhead size (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.Arrowhead" />)
for every leader line
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ArrowheadSize" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

<para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.LeaderLine.ArrowheadSize" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.ArrowheadSize" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.LeaderLine.OverrideFlags" /> property.
</para><para>
This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderAnnotContext" /> class. Values
should be equal, the value <see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.ArrowheadSize" /> is
assumed to be used.
</para>

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public Double ArrowheadSize { get; set; }
```

### Property Value

Double

