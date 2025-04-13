# CadDictionary Class

Represents a <see cref="T:ACadSharp.Objects.CadDictionary" /> object.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectDictionary" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Dictionary" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DefaultMemberAttribute
DxfNameAttribute
DxfSubClassAttribute
public class CadDictionary
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `DictionaryCloningFlags` | [ClonningFlags](ACadSharp.Objects.CadDictionary.ClonningFlags) | Duplicate record cloning flag (determines how to merge duplicate entries) | 
| `UInt64[]` | [EntryHandles](ACadSharp.Objects.CadDictionary.EntryHandles) | Soft-owner ID/handle to entry object | 
| `String[]` | [EntryNames](ACadSharp.Objects.CadDictionary.EntryNames) | Entry names | 
| `Boolean` | [HardOwnerFlag](ACadSharp.Objects.CadDictionary.HardOwnerFlag) | indicates that elements of the dictionary are to be treated as hard-owned. | 
| `CadObject` | [Item](ACadSharp.Objects.CadDictionary.Item(System.String)) |  | 
| `String` | [ObjectName](ACadSharp.Objects.CadDictionary.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.CadDictionary.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Objects.CadDictionary.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(ACadSharp.Objects.NonGraphicalObject)](ACadSharp.Objects.CadDictionary.Add(ACadSharp.Objects.NonGraphicalObject)) | Add a <see cref="T:ACadSharp.Objects.NonGraphicalObject" /> to the collection, this method triggers <see cref="E:ACadSharp.Objects.CadDictionary.OnAdd" /> | 
| `Void` | [Add(System.String, ACadSharp.Objects.NonGraphicalObject)](ACadSharp.Objects.CadDictionary.Add(System.String,_ACadSharp.Objects.NonGraphicalObject)) | Add a <see cref="T:ACadSharp.Objects.NonGraphicalObject" /> to the collection, this method triggers <see cref="E:ACadSharp.Objects.CadDictionary.OnAdd" /> | 
| `Void` | [Clear](ACadSharp.Objects.CadDictionary.Clear) | Removes all keys and values from the <see cref="T:ACadSharp.Objects.CadDictionary" />. | 
| `Boolean` | [ContainsKey(System.String)](ACadSharp.Objects.CadDictionary.ContainsKey(System.String)) | Determines whether the <see cref="T:ACadSharp.Objects.CadDictionary" /> contains the specified key. | 
| `T` | [GetEntry\<T\>(System.String)](ACadSharp.Objects.CadDictionary.GetEntry_T_(System.String)) | Gets the value associated with the specific key | 
| `IEnumerator<NonGraphicalObject>` | [GetEnumerator](ACadSharp.Objects.CadDictionary.GetEnumerator) |  | 
| `Boolean` | [Remove(System.String, ACadSharp.Objects.NonGraphicalObject@)](ACadSharp.Objects.CadDictionary.Remove(System.String,_ACadSharp.Objects.NonGraphicalObject@)) | Removes a <see cref="T:ACadSharp.Objects.NonGraphicalObject" /> from the collection, this method triggers <see cref="E:ACadSharp.Objects.CadDictionary.OnRemove" /> | 
| `Boolean` | [Remove(System.String)](ACadSharp.Objects.CadDictionary.Remove(System.String)) | Removes a <see cref="T:ACadSharp.Objects.NonGraphicalObject" /> from the collection, this method triggers <see cref="E:ACadSharp.Objects.CadDictionary.OnRemove" /> | 
| `Boolean` | [TryAdd(ACadSharp.Objects.NonGraphicalObject)](ACadSharp.Objects.CadDictionary.TryAdd(ACadSharp.Objects.NonGraphicalObject)) | Tries to add the <see cref="T:ACadSharp.Objects.NonGraphicalObject" /> entry using the name as key. | 
| `Boolean` | [TryGetEntry\<T\>(System.String, T@)](ACadSharp.Objects.CadDictionary.TryGetEntry_T_(System.String,_T@)) | Gets the value associated with the specific key | 

