# TextBottomAttachment Property

Gets or sets the text bottom attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextBottomAttachment" />).
This property override the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextBottomAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.TextBottomAttachment" />).
Values should be equal, the value of this property is assumed to be used.

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentType TextBottomAttachment { get; set; }
```

### Property Value

TextAttachmentType

## Value

A <see cref="T:ACadSharp.TextAttachmentType" /> having the values
	9 = Center,
	10 = Underline and Center
can be used ("vertical" attachment types).

