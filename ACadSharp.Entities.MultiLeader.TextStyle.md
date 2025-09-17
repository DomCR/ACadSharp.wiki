# TextStyle Property

Gets or sets the <see cref="P:ACadSharp.Entities.MultiLeader.TextStyle" /> to be used to display the text label of this
<see cref="T:ACadSharp.Entities.MultiLeader" />.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextStyle" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> class
(<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextStyle" />).
Values should be equal, the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextStyle" />
is assumed to be used.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public TextStyle TextStyle { get; set; }
```

### Property Value

TextStyle

