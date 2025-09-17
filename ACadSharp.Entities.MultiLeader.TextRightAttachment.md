# TextRightAttachment Property

Gets or sets the text right attachment type (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextRightAttachment" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.TextRightAttachment" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).

## Remarks

This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> class. Values
should be equal, the value <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextRightAttachment" /> is
assumed to be used.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public TextAttachmentType TextRightAttachment { get; set; }
```

### Property Value

TextAttachmentType

## Value

A <see cref="T:ACadSharp.TextAttachmentType" /> having the values 0-8 can be used
("horizontal" attachment types).

