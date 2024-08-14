# ObjectDictionaryCollection<T> Class

Object collection linked to a dictionary

## Definition

**Namespace:** [ACadSharp.Objects.Collections](ACadSharp.Objects.Collections)

**C#**

```C#
DefaultMemberAttribute
public abstractclass ObjectDictionaryCollection<T>
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `UInt64` | [Handle](ACadSharp.Objects.Collections.ObjectDictionaryCollection.Handle) | Unique handle for this object | 
| `T` | [Item](ACadSharp.Objects.Collections.ObjectDictionaryCollection.Item(System.String)) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(T)](ACadSharp.Objects.Collections.ObjectDictionaryCollection.Add(T)) | Add an entry to the collection | 
| `Void` | [Clear](ACadSharp.Objects.Collections.ObjectDictionaryCollection.Clear) | Removes all keys and values from the <see cref="T:ACadSharp.Objects.Collections.ObjectDictionaryCollection`1" />. | 
| `Boolean` | [ContainsKey(System.String)](ACadSharp.Objects.Collections.ObjectDictionaryCollection.ContainsKey(System.String)) | Determines whether the <see cref="T:ACadSharp.Objects.Collections.ObjectDictionaryCollection`1" /> contains the specified key. | 
| `IEnumerator<T>` | [GetEnumerator](ACadSharp.Objects.Collections.ObjectDictionaryCollection.GetEnumerator) |  | 
| `Boolean` | [Remove(System.String, T@)](ACadSharp.Objects.Collections.ObjectDictionaryCollection.Remove(System.String,_T@)) | Remove an entry from the collection. | 
| `Boolean` | [Remove(System.String)](ACadSharp.Objects.Collections.ObjectDictionaryCollection.Remove(System.String)) | Remove an entry from the collection. | 
| `Boolean` | [TryGetValue(System.String, T@)](ACadSharp.Objects.Collections.ObjectDictionaryCollection.TryGetValue(System.String,_T@)) | Gets the value associated with the specific key | 

