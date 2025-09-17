# PathType Property

Gets or sets a value indicating whether leaders are to be displayed as polyline,
a spline curve or invisible. This setting applies for all leader lines of the
multileader.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.PathType" /> property when the
<see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.PathType" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.PathType" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.PathType" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public MultiLeaderPathType PathType { get; set; }
```

### Property Value

MultiLeaderPathType

