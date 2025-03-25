# AlignmentPoint Property

X-axis direction vector(in WCS).

## Remarks

A group code 50 (rotation angle in radians) passed as DXF input is converted to the equivalent direction vector (if both a code 50 and codes 11, 21, 31 are passed, the last one wins). This is provided as a convenience for conversions from text objects

## Definition

**Namespace:** [ACadSharp.Entities.MText](ACadSharp.Entities.MText)

**C#**

```C#
DxfCodeValueAttribute
public XYZ AlignmentPoint { get; set; }
```

### Property Value

XYZ

