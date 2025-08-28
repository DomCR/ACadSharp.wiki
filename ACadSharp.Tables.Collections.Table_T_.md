# Table<T> Class



## Definition

**Namespace:** [ACadSharp.Tables.Collections](ACadSharp.Tables.Collections)

**C#**

```C#
DefaultMemberAttribute
DxfSubClassAttribute
public abstractclass Table<T>
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int32` | [Count](ACadSharp.Tables.Collections.Table.Count) | Gets the number of entries in this table | 
| `String` | [ObjectName](ACadSharp.Tables.Collections.Table.ObjectName) |  | 
| `String` | [SubclassMarker](ACadSharp.Tables.Collections.Table.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(T)](ACadSharp.Tables.Collections.Table.Add(T)) | Add a <see cref="T:ACadSharp.Tables.TableEntry" /> to the collection, this method triggers <see cref="E:ACadSharp.Tables.Collections.Table`1.OnAdd" /> | 
| `Void` | [AddRange(System.Collections.Generic.IEnumerable{T})](ACadSharp.Tables.Collections.Table.AddRange(System.Collections.Generic.IEnumerable{T})) | Add multiple <see cref="T:ACadSharp.Tables.TableEntry" /> to the collection, this method triggers <see cref="E:ACadSharp.Tables.Collections.Table`1.OnAdd" /> | 
| `Boolean` | [Contains(System.String)](ACadSharp.Tables.Collections.Table.Contains(System.String)) | Determines whether the <see cref="T:ACadSharp.Tables.Collections.Table`1" /> contains the specified key. | 
| `Void` | [CreateDefaultEntries](ACadSharp.Tables.Collections.Table.CreateDefaultEntries) | Create the default entries for the table if they don't exist | 
| `IEnumerator<T>` | [GetEnumerator](ACadSharp.Tables.Collections.Table.GetEnumerator) |  | 
| `T` | [Remove(System.String)](ACadSharp.Tables.Collections.Table.Remove(System.String)) | Removes a <see cref="T:ACadSharp.Tables.TableEntry" /> from the collection, this method triggers <see cref="E:ACadSharp.Tables.Collections.Table`1.OnRemove" /> | 
| `T` | [TryAdd(T)](ACadSharp.Tables.Collections.Table.TryAdd(T)) | Tries to add the item to the collection, if an item with the same name already exists it returns the existing item. | 
| `Boolean` | [TryGetValue(System.String, T@)](ACadSharp.Tables.Collections.Table.TryGetValue(System.String,_T@)) | Gets the value associated with the specified key. | 

