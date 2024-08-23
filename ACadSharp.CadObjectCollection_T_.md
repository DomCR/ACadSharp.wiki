# CadObjectCollection<T> Class

Collection formed by <see cref="T:ACadSharp.CadObject" /> managed by an owner.

## Definition

**Namespace:** [ACadSharp](ACadSharp)

**C#**

```C#
DefaultMemberAttribute
public class CadObjectCollection<T>
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int32` | [Count](ACadSharp.CadObjectCollection.Count) | Gets the number of elements that are contained in the collection. | 
| `T` | [Item](ACadSharp.CadObjectCollection.Item(System.Int32)) |  | 
| `CadObject` | [Owner](ACadSharp.CadObjectCollection.Owner) | Owner of the collection. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(T)](ACadSharp.CadObjectCollection.Add(T)) | Add a <see cref="T:ACadSharp.CadObject" /> to the collection, this method triggers <see cref="E:ACadSharp.CadObjectCollection`1.OnAdd" />. | 
| `Void` | [AddRange(System.Collections.Generic.IEnumerable{T})](ACadSharp.CadObjectCollection.AddRange(System.Collections.Generic.IEnumerable{T})) | Add multiple <see cref="T:ACadSharp.CadObject" /> to the collection, this method triggers <see cref="E:ACadSharp.CadObjectCollection`1.OnAdd" />. | 
| `Void` | [Clear](ACadSharp.CadObjectCollection.Clear) | Removes all elements from the Collection. | 
| `IEnumerator<T>` | [GetEnumerator](ACadSharp.CadObjectCollection.GetEnumerator) |  | 
| `T` | [Remove(T)](ACadSharp.CadObjectCollection.Remove(T)) | Removes a <see cref="T:ACadSharp.CadObject" /> from the collection, this method triggers <see cref="E:ACadSharp.CadObjectCollection`1.OnRemove" />. | 

