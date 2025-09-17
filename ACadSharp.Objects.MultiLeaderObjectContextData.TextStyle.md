# TextStyle Property

Gets or sets the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextStyle" /> to be used to display the text label of the
multileader.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextStyle" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.TextStyle" />).
Values should be equal, the value of this property is assumed to be used.

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public TextStyle TextStyle { get; set; }
```

### Property Value

TextStyle

