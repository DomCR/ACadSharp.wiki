# IExtendedDataHandleReference Class

Interface to define <see cref="T:ACadSharp.XData.ExtendedDataRecord" /> that are referencing another <see cref="T:ACadSharp.CadObject" />.

## Definition

**Namespace:** [ACadSharp.XData](ACadSharp.XData)

**C#**

```C#
public interface IExtendedDataHandleReference
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `UInt64` | [Value](ACadSharp.XData.IExtendedDataHandleReference.Value) | ulong value that points to a <see cref="P:ACadSharp.IHandledCadObject.Handle" />. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [ResolveReference(ACadSharp.CadDocument)](ACadSharp.XData.IExtendedDataHandleReference.ResolveReference(ACadSharp.CadDocument)) | Resolve the reference of for an specific <see cref="T:ACadSharp.CadDocument" />. | 

