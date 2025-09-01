# WriteShapes Property

The writer will not ignore the <see cref="T:ACadSharp.Entities.Shape" /> entities in the document.

## Remarks

Shapes can cause corruption for some documents due the lack of support for shx files in this library which cannot validate the correct shape format.

## Definition

**Namespace:** [ACadSharp.IO.CadWriterConfiguration](ACadSharp.IO.CadWriterConfiguration)

**C#**

```C#
public Boolean WriteShapes { get; set; }
```

### Property Value

Boolean

