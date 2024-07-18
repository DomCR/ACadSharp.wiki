# WriteAllHeaderVariables Property

Flag to write all the header variables in the dxf file

## Remarks

Some variables are version sensitive, writing all the variables may cause a crash in other applications, to write an specific variable add it to the <see cref="M:ACadSharp.IO.DxfWriterConfiguration.AddHeaderVariable(System.String)" /> set

## Definition

**Namespace:** [ACadSharp.IO.DxfWriterConfiguration](ACadSharp.IO.DxfWriterConfiguration)

**C#**

```C#
public Boolean WriteAllHeaderVariables { get; set; }
```

### Property Value

Boolean

## Value

false

