# CadObjectCollection`1 Class



## Definition

**Namespace:** [ACadSharp](ACadSharp)

**C#**

```C#
public class CadObjectCollection`1
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int32` | [Count](ACadSharp.CadObjectCollection`1.Count) | Gets the number of elements that are contained in the collection | 
| `T` | [Item](ACadSharp.CadObjectCollection`1.Item(System.Int32)) |  | 
| `CadObject` | [Owner](ACadSharp.CadObjectCollection`1.Owner) | Owner of the collection | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(T)](ACadSharp.CadObjectCollection`1.Add(T)) | Add a <see cref="T:ACadSharp.CadObject" /> to the collection, this method triggers <see cref="E:ACadSharp.CadObjectCollection`1.OnAdd" /> | 
| `Void` | [AddRange(System.Collections.Generic.IEnumerable{T})](ACadSharp.CadObjectCollection`1.AddRange(System.Collections.Generic.IEnumerable{T})) | Add multiple <see cref="T:ACadSharp.CadObject" /> to the collection, this method triggers <see cref="E:ACadSharp.CadObjectCollection`1.OnAdd" /> | 
| `Void` | [Clear](ACadSharp.CadObjectCollection`1.Clear) | Removes all elements from the Collection | 
| `IEnumerator`1` | [GetEnumerator](ACadSharp.CadObjectCollection`1.GetEnumerator) |  | 
| `T` | [Remove(T)](ACadSharp.CadObjectCollection`1.Remove(T)) | Removes a <see cref="T:ACadSharp.CadObject" /> from the collection, this method triggers <see cref="E:ACadSharp.CadObjectCollection`1.OnRemove" /> | 

