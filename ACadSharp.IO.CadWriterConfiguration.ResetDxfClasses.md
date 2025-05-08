# ResetDxfClasses Property

Resets the <see cref="T:ACadSharp.Classes.DxfClass" /> collection in the <see cref="T:ACadSharp.CadDocument" /> before writing it.

## Remarks

Sometimes the files are corrupted by badly formed dxf classes, is recommended to keep this flag set.

## Definition

**Namespace:** [ACadSharp.IO.CadWriterConfiguration](ACadSharp.IO.CadWriterConfiguration)

**C#**

```C#
public Boolean ResetDxfClasses { get; set; }
```

### Property Value

Boolean

## Value

default: true

