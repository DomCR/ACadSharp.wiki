# BaseUCS Property

UCSTableRecord of base UCS if UCS is orthographic (<see cref="P:ACadSharp.Objects.Layout.UcsOrthographicType" /> is non-zero).

## Remarks

If not present and <see cref="P:ACadSharp.Objects.Layout.UcsOrthographicType" /> is non-zero, then base UCS is taken to be WORLD.

## Definition

**Namespace:** [ACadSharp.Objects.Layout](ACadSharp.Objects.Layout)

**C#**

```C#
DxfCodeValueAttribute
public UCS BaseUCS { get; set; }
```

### Property Value

UCS

