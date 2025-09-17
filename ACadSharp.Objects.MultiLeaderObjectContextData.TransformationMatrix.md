# TransformationMatrix Property

Gets a array of 16 doubles containg the complete transformation
matrix.

## Remarks

<para>
Order of transformation is:
</para>
<list type="ordered">
<item>Rotation,</item>
<item>OCS to WCS (using normal vector),</item>
<item>Scaling (using scale vector),</item>
<item>Translation (using location)</item>
</list>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderObjectContextData](ACadSharp.Objects.MultiLeaderObjectContextData)

**C#**

```C#
DxfCodeValueAttribute
public Matrix4 TransformationMatrix { get; set; }
```

### Property Value

Matrix4

