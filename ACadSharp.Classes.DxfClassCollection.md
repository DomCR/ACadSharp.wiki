# DxfClassCollection Class



## Definition

**Namespace:** [ACadSharp.Classes](ACadSharp.Classes)

**C#**

```C#
public class DxfClassCollection
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int32` | [Count](ACadSharp.Classes.DxfClassCollection.Count) |  | 
| `Boolean` | [IsReadOnly](ACadSharp.Classes.DxfClassCollection.IsReadOnly) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(ACadSharp.Classes.DxfClass)](ACadSharp.Classes.DxfClassCollection.Add(ACadSharp.Classes.DxfClass)) | Add a dxf class to the collection if the <see cref="P:ACadSharp.Classes.DxfClass.DxfName" /> is not present | 
| `Void` | [AddOrUpdate(ACadSharp.Classes.DxfClass)](ACadSharp.Classes.DxfClassCollection.AddOrUpdate(ACadSharp.Classes.DxfClass)) | Add a dxf class to the collection or updates the existing one if the <see cref="P:ACadSharp.Classes.DxfClass.DxfName" /> is already in the collection | 
| `Void` | [Clear](ACadSharp.Classes.DxfClassCollection.Clear) |  | 
| `Boolean` | [Contains(ACadSharp.Classes.DxfClass)](ACadSharp.Classes.DxfClassCollection.Contains(ACadSharp.Classes.DxfClass)) |  | 
| `Boolean` | [Contains(System.String)](ACadSharp.Classes.DxfClassCollection.Contains(System.String)) | Determines whether the Collection contains a specific <see cref="P:ACadSharp.Classes.DxfClass.DxfName" />. | 
| `Void` | [CopyTo(ACadSharp.Classes.DxfClass[], System.Int32)](ACadSharp.Classes.DxfClassCollection.CopyTo(ACadSharp.Classes.DxfClass[],_System.Int32)) |  | 
| `DxfClass` | [GetByClassNumber(System.Int16)](ACadSharp.Classes.DxfClassCollection.GetByClassNumber(System.Int16)) | Gets the dxf class associated with <see cref="P:ACadSharp.Classes.DxfClass.ClassNumber" />. | 
| `DxfClass` | [GetByName(System.String)](ACadSharp.Classes.DxfClassCollection.GetByName(System.String)) | Gets the dxf class associated with <see cref="P:ACadSharp.Classes.DxfClass.DxfName" />. | 
| `IEnumerator<DxfClass>` | [GetEnumerator](ACadSharp.Classes.DxfClassCollection.GetEnumerator) |  | 
| `Boolean` | [Remove(ACadSharp.Classes.DxfClass)](ACadSharp.Classes.DxfClassCollection.Remove(ACadSharp.Classes.DxfClass)) |  | 
| `Boolean` | [TryGetByClassNumber(System.Int16, ACadSharp.Classes.DxfClass@)](ACadSharp.Classes.DxfClassCollection.TryGetByClassNumber(System.Int16,_ACadSharp.Classes.DxfClass@)) | Gets the dxf class associated with <see cref="P:ACadSharp.Classes.DxfClass.ClassNumber" />. | 
| `Boolean` | [TryGetByName(System.String, ACadSharp.Classes.DxfClass@)](ACadSharp.Classes.DxfClassCollection.TryGetByName(System.String,_ACadSharp.Classes.DxfClass@)) | Gets the dxf class associated with <see cref="P:ACadSharp.Classes.DxfClass.DxfName" />. | 

