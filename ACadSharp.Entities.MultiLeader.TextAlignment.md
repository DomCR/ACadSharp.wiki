# TextAlignment Property

Gets or sets the text alignement type.

## Remarks

<para>
The Open Design Specification for DWG documents this property as <i>Unknown</i>,
DXF reference as <i>Text Aligment Type</i>.
Available DWG and DXF sample documents saved by AutoCAD return always 0=Left.
</para>
<para>
This property is also exposed by the <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> class. Values
should be equal, the value <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.TextAlignment" /> is
assumed to be used.
</para>

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public TextAlignmentType TextAlignment { get; set; }
```

### Property Value

TextAlignmentType

