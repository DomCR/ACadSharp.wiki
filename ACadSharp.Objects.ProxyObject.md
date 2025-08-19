# ProxyObject Class

Represents a <see cref="T:ACadSharp.Objects.ProxyObject" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectProxyObject" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.ProxyObject" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class ProxyObject
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Stream` | [BinaryData](ACadSharp.Objects.ProxyObject.BinaryData) |  | 
| `Int32` | [ClassId](ACadSharp.Objects.ProxyObject.ClassId) | Application object's class ID. | 
| `Stream` | [Data](ACadSharp.Objects.ProxyObject.Data) |  | 
| `Int32` | [DrawingFormat](ACadSharp.Objects.ProxyObject.DrawingFormat) | Object drawing format when it becomes a proxy: <br />
Low word is AcDbDwgVersion. <br />
High word is MaintenanceReleaseVersion. | 
| `DxfClass` | [DxfClass](ACadSharp.Objects.ProxyObject.DxfClass) | Application object's class. | 
| `Int32` | [MaintenanceVersion](ACadSharp.Objects.ProxyObject.MaintenanceVersion) |  | 
| `String` | [ObjectName](ACadSharp.Objects.ProxyObject.ObjectName) |  | 
| `Boolean` | [OriginalDataFormatDxf](ACadSharp.Objects.ProxyObject.OriginalDataFormatDxf) | Original custom object data format. | 
| `Int32` | [ProxyClassId](ACadSharp.Objects.ProxyObject.ProxyClassId) | Proxy object class ID. | 
| `String` | [SubclassMarker](ACadSharp.Objects.ProxyObject.SubclassMarker) |  | 
| `ACadVersion` | [Version](ACadSharp.Objects.ProxyObject.Version) |  | 

