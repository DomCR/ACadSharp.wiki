# ArrowheadSize Property

Gets or sets the arrowhead size (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.Arrowhead" />)
for every leader line.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ArrowheadSize" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

<para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.ArrowheadSize" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.ArrowheadSize" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para><para>
This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.ArrowheadSize" />).
Values should be equal, the value of this property is assumed to be used.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public Double ArrowheadSize { get; set; }
```

### Property Value

Double

## Value

The value returned is the value entered in AutoCAD multiplied with the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.ScaleFactor" />.

