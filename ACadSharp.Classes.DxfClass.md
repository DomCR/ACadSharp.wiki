# DxfClass Class



## Definition

**Namespace:** [ACadSharp.Classes](ACadSharp.Classes)

**C#**

```C#
public class DxfClass
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [ApplicationName](ACadSharp.Classes.DxfClass.ApplicationName) | Application name.
Posted in Alert box when a class definition listed in this section is not currently loaded. | 
| `Int16` | [ClassNumber](ACadSharp.Classes.DxfClass.ClassNumber) | Class number. | 
| `String` | [CppClassName](ACadSharp.Classes.DxfClass.CppClassName) | C++ class name.
Used to bind with software that defines object class behavior; always unique. | 
| `ACadVersion` | [DwgVersion](ACadSharp.Classes.DxfClass.DwgVersion) |  | 
| `String` | [DxfName](ACadSharp.Classes.DxfClass.DxfName) | Class DXF record name; always unique. | 
| `Int32` | [InstanceCount](ACadSharp.Classes.DxfClass.InstanceCount) | Instance count for a custom class. | 
| `Boolean` | [IsAnEntity](ACadSharp.Classes.DxfClass.IsAnEntity) | Is-an-entity flag.
Set to 1 if class was derived from the AcDbEntity class and can reside in the BLOCKS or ENTITIES section.
If 0, instances may appear only in the OBJECTS section | 
| `Int16` | [ItemClassId](ACadSharp.Classes.DxfClass.ItemClassId) | Item class id. | 
| `ProxyFlags` | [ProxyFlags](ACadSharp.Classes.DxfClass.ProxyFlags) | Proxy capabilities flag.
Bit-coded value that indicates the capabilities of this object as a proxy. | 
| `Boolean` | [WasZombie](ACadSharp.Classes.DxfClass.WasZombie) | Was-a-proxy flag.
Set to 1 if class was not loaded when this DXF file was created, and 0 otherwise. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [ToString](ACadSharp.Classes.DxfClass.ToString) |  | 

