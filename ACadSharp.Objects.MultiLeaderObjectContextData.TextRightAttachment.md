# TextRightAttachment Property

Gets or sets the text top attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextRightAttachment" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextRightAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Entities.MultiLeader" /> class
(<see cref="P:ACadSharp.Entities.MultiLeader.TextRightAttachment" />).
Values should be equal, the value of this property is assumed to be used.

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentType TextRightAttachment { get; set; }
```

### Property Value

TextAttachmentType

## Value

A <see cref="T:ACadSharp.TextAttachmentType" /> having the values 0-8 
can be used ("horizontal" attachment types).

