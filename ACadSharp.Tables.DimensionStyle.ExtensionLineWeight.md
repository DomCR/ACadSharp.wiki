# ExtensionLineWeight Property

Assigns line weight to extension lines
(see DIMLWE System Variable).

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public LineWeightType ExtensionLineWeight { get; set; }
```

### Property Value

LineWeightType

## Value

Positive values represent line weight in hundredths of millimeters.
(Multiply a value by 2540 to convert values from inches to hundredths of millimeters.)

