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
| `Boolean` | [UpdateDimensionsInBlocks](ACadSharp.IO.CadWriterConfiguration.UpdateDimensionsInBlocks) |  Update the blocks that visualize the dimensions in the model space. | 
| `Boolean` | [UpdateDimensionsInModel](ACadSharp.IO.CadWriterConfiguration.UpdateDimensionsInModel) | Update the blocks that visualize the dimensions in the blocks. | 
| `Boolean` | [WriteShapes](ACadSharp.IO.CadWriterConfiguration.WriteShapes) | The writer will not ignore the <see cref="T:ACadSharp.Entities.Shape" /> entities in the document. | 
| `Boolean` | [WriteXData](ACadSharp.IO.CadWriterConfiguration.WriteXData) | The writer will not ignore the <see cref="T:ACadSharp.XData.ExtendedData" /> collection in the <see cref="T:ACadSharp.CadObject" />. | 
| `Boolean` | [WriteXRecords](ACadSharp.IO.CadWriterConfiguration.WriteXRecords) | The writer will not ignore the <see cref="T:ACadSharp.Objects.XRecord" /> objects in the document. | 

