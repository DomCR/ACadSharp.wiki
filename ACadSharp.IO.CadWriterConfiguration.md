# CadWriterConfiguration Class

Configuration for the <see cref="T:ACadSharp.IO.CadWriterBase`1" /> class.

## Definition

**Namespace:** [ACadSharp.IO](ACadSharp.IO)

**C#**

```C#
public class CadWriterConfiguration
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Boolean` | [CloseStream](ACadSharp.IO.CadWriterConfiguration.CloseStream) | The writer will close the stream once the operation is completed. | 
| `Boolean` | [ResetDxfClasses](ACadSharp.IO.CadWriterConfiguration.ResetDxfClasses) | Resets the <see cref="T:ACadSharp.Classes.DxfClass" /> collection in the <see cref="T:ACadSharp.CadDocument" /> before writing it. | 
| `Boolean` | [WriteXData](ACadSharp.IO.CadWriterConfiguration.WriteXData) | The writer will not ignore the <see cref="T:ACadSharp.XData.ExtendedData" /> collection in the <see cref="T:ACadSharp.CadObject" />. | 
| `Boolean` | [WriteXRecords](ACadSharp.IO.CadWriterConfiguration.WriteXRecords) | The writer will not ignore the <see cref="T:ACadSharp.Objects.XRecord" /> objects in the document. | 

