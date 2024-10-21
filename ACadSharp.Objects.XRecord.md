# XRecord Class

Represents a <see cref="T:ACadSharp.Objects.XRecord" /> object.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectXRecord" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.XRecord" />
<br />
<br />
Is not recommended to modify, add or remove entries to an XRecord unless you know what consequences will cause in the document.

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class XRecord
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `DictionaryCloningFlags` | [CloningFlags](ACadSharp.Objects.XRecord.CloningFlags) | Duplicate record cloning flag (determines how to merge duplicate entries) | 
| `IEnumerable<Entry>` | [Entries](ACadSharp.Objects.XRecord.Entries) |  | 
| `String` | [ObjectName](ACadSharp.Objects.XRecord.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.XRecord.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Objects.XRecord.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [CreateEntry(System.Int32, System.Object)](ACadSharp.Objects.XRecord.CreateEntry(System.Int32,_System.Object)) |  | 

