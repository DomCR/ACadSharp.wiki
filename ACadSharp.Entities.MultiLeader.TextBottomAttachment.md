# TextBottomAttachment Property

Gets or sets the text bottom attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextBottomAttachment" />).
This property override the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextBottomAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> class. Values
should be equal, the value <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextBottomAttachment" /> is
assumed to be used.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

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

