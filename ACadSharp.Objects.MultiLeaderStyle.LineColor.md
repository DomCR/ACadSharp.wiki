# LineColor Property

Gets or sets color to be applied all leader lines of the multileader.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.LineColor" /> property when the
<see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LineColor" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.LineColor" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.LineColor" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public Color LineColor { get; set; }
```

### Property Value

Color

