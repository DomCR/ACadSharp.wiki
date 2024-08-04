# TextInsideExtensions Property

Draws text between extension lines
(see DIMTIX System Variable).

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Boolean TextInsideExtensions { get; set; }
```

### Property Value

Boolean

## Value

<para>
<b>false</b>: For linear and angular dimensions, dimension text is placed
inside the extension lines if there is sufficient room.
</para>
<para>
<b>true</b>: Draws dimension text between the extension lines even if it
would ordinarily be placed outside those lines.
For radius and diameter dimensions, TextInsideExtensions on (true) always forces
the dimension text outside the circle or arc.
</para>

