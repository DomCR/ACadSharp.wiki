# LandingDistance Property

Gets or sets the landing distance, i.e. the length of the dogleg, for this <see cref="T:ACadSharp.Entities.MultiLeader" />.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LandingDistance" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

<para>
There is only one field for the landing distance in the multileader property grid.
The value entered arrives in this property and the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderRoot.LandingDistance" />
property. If two leader roots exist both receive the same value. I seems
<see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.LandingDistance" /> flag is never set.
</para>

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public Double LandingDistance { get; set; }
```

### Property Value

Double

