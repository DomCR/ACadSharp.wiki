# PostFix Property

Specifies a text prefix or suffix (or both) to the dimension measurement
(see DIMPOST System Variable).

## Remarks

<para>
For example, to establish a suffix for millimeters, set <i>PostFix</i> to mm;
a distance of 19.2 units would be displayed as 19.2 mm.
</para>
<para>
If tolerances are turned on, the suffix is applied to the tolerances
as well as to the main dimension.
</para>
<para>
Use &lt;&gt; to indicate placement of the text in relation to the dimension value.
For example, enter &lt;&gt; mm to display a 5.0 millimeter radial dimension as "5.0mm".
If you entered mm &lt;&gt;, the dimension would be displayed as "mm 5.0". Use the &lt;&gt;
mechanism for angular dimensions.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public String PostFix { get; set; }
```

### Property Value

String

