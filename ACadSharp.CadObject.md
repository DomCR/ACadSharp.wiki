# CadObject Class

Represents an element in a CadDocument

## Definition

**Namespace:** [ACadSharp](ACadSharp)

**C#**

```C#
public abstractclass CadObject
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadDocument` | [Document](ACadSharp.CadObject.Document) | Document where this element belongs. | 
| `ExtendedDataDictionary` | [ExtendedData](ACadSharp.CadObject.ExtendedData) | Extended data attached to this object. | 
| `UInt64` | [Handle](ACadSharp.CadObject.Handle) | Unique handle for this object | 
| `Boolean` | [HasDynamicSubclass](ACadSharp.CadObject.HasDynamicSubclass) | Flag that indicates if this object has a dynamic dxf sublcass. | 
| `String` | [ObjectName](ACadSharp.CadObject.ObjectName) | The CAD class name of an object | 
| `ObjectType` | [ObjectType](ACadSharp.CadObject.ObjectType) | Get the object type | 
| `IHandledCadObject` | [Owner](ACadSharp.CadObject.Owner) | Soft-pointer ID/handle to owner object | 
| `Dictionary<UInt64, CadObject>` | [Reactors](ACadSharp.CadObject.Reactors) | Objects that are attached to this object. | 
| `String` | [SubclassMarker](ACadSharp.CadObject.SubclassMarker) | Object Subclass marker | 
| `CadDictionary` | [XDictionary](ACadSharp.CadObject.XDictionary) | Extended Dictionary object. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.CadObject.Clone) | Creates a new object that is a copy of the current instance. | 
| `CadDictionary` | [CreateExtendedDictionary](ACadSharp.CadObject.CreateExtendedDictionary) | Creates the extended dictionary if null. | 
| `String` | [ToString](ACadSharp.CadObject.ToString) |  | 

