# DxfReader Class

Class for reading a DXF file into a <see cref="T:ACadSharp.CadDocument"></see>.

## Definition

**Namespace:** [ACadSharp.IO](ACadSharp.IO)

**C#**

```C#
public class DxfReader
```

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Dispose](ACadSharp.IO.DxfReader.Dispose) |  | 
| `Boolean` | [IsBinary](ACadSharp.IO.DxfReader.IsBinary) | Check if the file format is in binary. | 
| `CadDocument` | [Read](ACadSharp.IO.DxfReader.Read) | Read the cad document. | 
| `List<Entity>` | [ReadEntities](ACadSharp.IO.DxfReader.ReadEntities) | Read only the entities section in the dxf document | 
| `CadHeader` | [ReadHeader](ACadSharp.IO.DxfReader.ReadHeader) | Read the Cad header section of the file. | 
| `CadDocument` | [ReadTables](ACadSharp.IO.DxfReader.ReadTables) | Read only the tables section in the dxf document | 

