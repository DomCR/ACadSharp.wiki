# TextHeight Property

Get or sets the text height for the lext label of the multileader
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextHeight" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextHeight" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public Double TextHeight { get; set; }
```

### Property Value

Double

## Value

The value returned is the value entered in AutoCAD multiplied with the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.ScaleFactor" />.

