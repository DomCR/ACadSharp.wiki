# Table`1 Class



## Definition

**Namespace:** [ACadSharp.Tables.Collections](ACadSharp.Tables.Collections)

**C#**

```C#
public abstractclass Table`1
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int32` | [Count](ACadSharp.Tables.Collections.Table`1.Count) | Gets the number of entries in this table | 
| `T` | [Item](ACadSharp.Tables.Collections.Table`1.Item(System.String)) |  | 
| `String` | [ObjectName](ACadSharp.Tables.Collections.Table`1.ObjectName) |  | 
| `String` | [SubclassMarker](ACadSharp.Tables.Collections.Table`1.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(T)](ACadSharp.Tables.Collections.Table`1.Add(T)) | Add a <see cref="T:ACadSharp.Tables.TableEntry" /> to the collection, this method triggers <see cref="E:ACadSharp.Tables.Collections.Table`1.OnAdd" /> | 
| `Void` | [AddRange(System.Collections.Generic.IEnumerable{T})](ACadSharp.Tables.Collections.Table`1.AddRange(System.Collections.Generic.IEnumerable{T})) | Add multiple <see cref="T:ACadSharp.Tables.TableEntry" /> to the collection, this method triggers <see cref="E:ACadSharp.Tables.Collections.Table`1.OnAdd" /> | 
| `Boolean` | [Contains(System.String)](ACadSharp.Tables.Collections.Table`1.Contains(System.String)) | Determines whether the <see cref="T:ACadSharp.Tables.Collections.Table`1" /> contains the specified key. | 
| `Void` | [CreateDefaultEntries](ACadSharp.Tables.Collections.Table`1.CreateDefaultEntries) | Create the default entries for the table if they don't exist | 
| `IEnumerator`1` | [GetEnumerator](ACadSharp.Tables.Collections.Table`1.GetEnumerator) |  | 
| `T` | [Remove(System.String)](ACadSharp.Tables.Collections.Table`1.Remove(System.String)) | Removes a <see cref="T:ACadSharp.Tables.TableEntry" /> from the collection, this method triggers <see cref="E:ACadSharp.Tables.Collections.Table`1.OnRemove" /> | 
| `Boolean` | [TryGetValue(System.String, T@)](ACadSharp.Tables.Collections.Table`1.TryGetValue(System.String,_T@)) | Gets the value associated with the specified key. | 

