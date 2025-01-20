# ExtendedDataDictionary Class



## Definition

**Namespace:** [ACadSharp.XData](ACadSharp.XData)

**C#**

```C#
public class ExtendedDataDictionary
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Owner](ACadSharp.XData.ExtendedDataDictionary.Owner) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(ACadSharp.Tables.AppId, ACadSharp.XData.ExtendedData)](ACadSharp.XData.ExtendedDataDictionary.Add(ACadSharp.Tables.AppId,_ACadSharp.XData.ExtendedData)) |  | 
| `Void` | [Add(ACadSharp.Tables.AppId, System.Collections.Generic.IEnumerable{ACadSharp.XData.ExtendedDataRecord})](ACadSharp.XData.ExtendedDataDictionary.Add(ACadSharp.Tables.AppId,_System.Collections.Generic.IEnumerable{ACadSharp.XData.ExtendedDataRecord})) | Add ExtendedData for a specific AppId to the Dictionary. | 
| `Void` | [Add(ACadSharp.Tables.AppId)](ACadSharp.XData.ExtendedDataDictionary.Add(ACadSharp.Tables.AppId)) |  | 
| `Void` | [Clear](ACadSharp.XData.ExtendedDataDictionary.Clear) | Clear all Dictionary entries. | 
| `Boolean` | [ContainsKey(ACadSharp.Tables.AppId)](ACadSharp.XData.ExtendedDataDictionary.ContainsKey(ACadSharp.Tables.AppId)) | Check whether a AppId is given in the Dictionary. | 
| `Boolean` | [ContainsKeyName(System.String)](ACadSharp.XData.ExtendedDataDictionary.ContainsKeyName(System.String)) |  | 
| `ExtendedData` | [Get(ACadSharp.Tables.AppId)](ACadSharp.XData.ExtendedDataDictionary.Get(ACadSharp.Tables.AppId)) | Get ExtendedData for a specific AppId from the Dictionary. | 
| `ExtendedData` | [Get(System.String)](ACadSharp.XData.ExtendedDataDictionary.Get(System.String)) |  | 
| `IEnumerator<KeyValuePair<AppId, ExtendedData>>` | [GetEnumerator](ACadSharp.XData.ExtendedDataDictionary.GetEnumerator) |  | 
| `IDictionary<String, ExtendedData>` | [GetExtendedDataByName](ACadSharp.XData.ExtendedDataDictionary.GetExtendedDataByName) | Get the different extended data by it's name. | 
| `Boolean` | [TryGet(ACadSharp.Tables.AppId, ACadSharp.XData.ExtendedData@)](ACadSharp.XData.ExtendedDataDictionary.TryGet(ACadSharp.Tables.AppId,_ACadSharp.XData.ExtendedData@)) | Try to get ExtendedData for a specific AppId from the Dictionary. | 
| `Boolean` | [TryGet(System.String, ACadSharp.XData.ExtendedData@)](ACadSharp.XData.ExtendedDataDictionary.TryGet(System.String,_ACadSharp.XData.ExtendedData@)) |  | 

