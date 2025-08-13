# BoundaryPoints Property

Clip boundary definition point (in OCS). <br />
Always 2 or more based on an xref scale of 1.

## Remarks

2 points = Rectangular clip boundary (lower-left and upper-right) <br />
greater than 2 points = Polyline clip boundary

## Definition

**Namespace:** [ACadSharp.Objects.SpatialFilter](ACadSharp.Objects.SpatialFilter)

**C#**

```C#
DxfCodeValueAttribute
DxfCollectionCodeValueAttribute
public List<XY> BoundaryPoints { get; set; }
```

### Property Value

List<XY>

