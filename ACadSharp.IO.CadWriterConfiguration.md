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
| `Boolean` | [WriteXData](ACadSharp.IO.CadWriterConfiguration.WriteXData) | Will not ignore the <see cref="T:ACadSharp.XData.ExtendedData" /> collection in the <see cref="T:ACadSharp.CadObject" />. | 
| `Boolean` | [WriteXRecords](ACadSharp.IO.CadWriterConfiguration.WriteXRecords) | Will not ignore the <see cref="T:ACadSharp.Objects.XRecord" /> objects in the document. | 

