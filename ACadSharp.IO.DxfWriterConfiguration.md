# DxfWriterConfiguration Class

Configuration for writing DWG files.

## Definition

**Namespace:** [ACadSharp.IO](ACadSharp.IO)

**C#**

```C#
public class DxfWriterConfiguration
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `IEnumerable<String>` | [HeaderVariables](ACadSharp.IO.DxfWriterConfiguration.HeaderVariables) | Header variables to write in the dxf file | 
| `Boolean` | [WriteAllHeaderVariables](ACadSharp.IO.DxfWriterConfiguration.WriteAllHeaderVariables) | Flag to write all the header variables in the dxf file | 
| `Boolean` | [WriteOptionalValues](ACadSharp.IO.DxfWriterConfiguration.WriteOptionalValues) | Write the Dxf optional values. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [AddHeaderVariable(System.String)](ACadSharp.IO.DxfWriterConfiguration.AddHeaderVariable(System.String)) | Add a Header variable name to be added in the dxf document | 
| `Boolean` | [RemoveHeaderVariable(System.String)](ACadSharp.IO.DxfWriterConfiguration.RemoveHeaderVariable(System.String)) | Remove a Header variable name so is not added in the dxf document | 

