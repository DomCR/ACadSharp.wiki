# LandingGap Property

Gets or sets the landing gap. This is the distance between the leader end point or, if present,
the end of the dogleg and the text label or the content block.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LandingGap" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LandingGap" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double LandingGap { get; set; }
```

### Property Value

Double

