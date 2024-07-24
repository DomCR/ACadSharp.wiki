# ObjectDictionaryCollection`1 Class

Object collection linked to a dictionary

## Definition

**Namespace:** [ACadSharp.Objects.Collections](ACadSharp.Objects.Collections)

**C#**

```C#
public abstractclass ObjectDictionaryCollection`1
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `UInt64` | [Handle](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.Handle) | Unique handle for this object | 
| `T` | [Item](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.Item(System.String)) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(T)](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.Add(T)) | Add an entry to the collection | 
| `Boolean` | [ContainsKey(System.String)](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.ContainsKey(System.String)) | Determines whether the <see cref="T:ACadSharp.Objects.Collections.ObjectDictionaryCollection`1" /> contains the specified key. | 
| `IEnumerator`1` | [GetEnumerator](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.GetEnumerator) |  | 
| `Boolean` | [Remove(System.String, T@)](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.Remove(System.String,_T@)) | Remove an entry from the collection. | 
| `Boolean` | [Remove(System.String)](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.Remove(System.String)) | Remove an entry from the collection. | 
| `Boolean` | [TryGetValue(System.String, T@)](ACadSharp.Objects.Collections.ObjectDictionaryCollection`1.TryGetValue(System.String,_T@)) | Gets the value associated with the specific key | 

