# ExtendedDataDictionary Class

Dictionary containing all the extended data for a giving <see cref="T:ACadSharp.CadObject" />, 
each entry is identified with an <see cref="T:ACadSharp.Tables.AppId" /> key that identifies the application that
has added the collection of Extended Data (XData) into the object.

## Definition

**Namespace:** [ACadSharp.XData](ACadSharp.XData)

**C#**

```C#
public class ExtendedDataDictionary
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Owner](ACadSharp.XData.ExtendedDataDictionary.Owner) | Owner of the Extended Data dictionary. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(ACadSharp.Tables.AppId, ACadSharp.XData.ExtendedData)](ACadSharp.XData.ExtendedDataDictionary.Add(ACadSharp.Tables.AppId,_ACadSharp.XData.ExtendedData)) | Add ExtendedData for a specific <see cref="T:ACadSharp.Tables.AppId" /> to the Dictionary. | 
| `Void` | [Add(ACadSharp.Tables.AppId, System.Collections.Generic.IEnumerable{ACadSharp.XData.ExtendedDataRecord})](ACadSharp.XData.ExtendedDataDictionary.Add(ACadSharp.Tables.AppId,_System.Collections.Generic.IEnumerable{ACadSharp.XData.ExtendedDataRecord})) | Add ExtendedData for a specific <see cref="T:ACadSharp.Tables.AppId" /> to the Dictionary. | 
| `Void` | [Add(ACadSharp.Tables.AppId)](ACadSharp.XData.ExtendedDataDictionary.Add(ACadSharp.Tables.AppId)) | Add an empty entry of ExtendedData for a given <see cref="T:ACadSharp.Tables.AppId" />. | 
| `Void` | [Clear](ACadSharp.XData.ExtendedDataDictionary.Clear) | Clear all Dictionary entries. | 
| `Boolean` | [ContainsKey(ACadSharp.Tables.AppId)](ACadSharp.XData.ExtendedDataDictionary.ContainsKey(ACadSharp.Tables.AppId)) | Check whether a given AppId is in the Dictionary. | 
| `Boolean` | [ContainsKeyName(System.String)](ACadSharp.XData.ExtendedDataDictionary.ContainsKeyName(System.String)) | Check whether a given AppId is in the Dictionary. | 
| `ExtendedData` | [Get(ACadSharp.Tables.AppId)](ACadSharp.XData.ExtendedDataDictionary.Get(ACadSharp.Tables.AppId)) | Get ExtendedData for a specific <see cref="T:ACadSharp.Tables.AppId" /> from the Dictionary. | 
| `ExtendedData` | [Get(System.String)](ACadSharp.XData.ExtendedDataDictionary.Get(System.String)) | Get the Extended data for a given <see cref="T:ACadSharp.Tables.AppId" /> name. | 
| `IEnumerator<KeyValuePair<AppId, ExtendedData>>` | [GetEnumerator](ACadSharp.XData.ExtendedDataDictionary.GetEnumerator) |  | 
| `IDictionary<String, ExtendedData>` | [GetExtendedDataByName](ACadSharp.XData.ExtendedDataDictionary.GetExtendedDataByName) | Get the different extended data by it's name. | 
| `Boolean` | [TryGet(ACadSharp.Tables.AppId, ACadSharp.XData.ExtendedData@)](ACadSharp.XData.ExtendedDataDictionary.TryGet(ACadSharp.Tables.AppId,_ACadSharp.XData.ExtendedData@)) | Try to get ExtendedData for a specific <see cref="T:ACadSharp.Tables.AppId" /> from the Dictionary. | 
| `Boolean` | [TryGet(System.String, ACadSharp.XData.ExtendedData@)](ACadSharp.XData.ExtendedDataDictionary.TryGet(System.String,_ACadSharp.XData.ExtendedData@)) | Try to get ExtendedData for a specific <see cref="T:ACadSharp.Tables.AppId" /> name from the Dictionary. | 

