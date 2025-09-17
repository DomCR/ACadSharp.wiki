# ScaleFactor Property

Gets or sets the scale factor for the <see cref="P:ACadSharp.Objects.MultiLeaderStyle.ArrowheadSize" />, <see cref="P:ACadSharp.Objects.MultiLeaderStyle.LandingDistance" />,
<see cref="P:ACadSharp.Objects.MultiLeaderStyle.LandingGap" />, <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextHeight" />, and the elements of <see cref="P:ACadSharp.Objects.MultiLeaderStyle.BlockContentScale" />.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.ScaleFactor" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ScaleFactor" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double ScaleFactor { get; set; }
```

### Property Value

Double

