# ProxyEntity Class

Represents a <see cref="T:ACadSharp.Entities.ProxyEntity" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityProxyEntity" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.ProxyEntity" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class ProxyEntity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int32` | [ClassId](ACadSharp.Entities.ProxyEntity.ClassId) | Application dxf class ID. | 
| `Int32` | [DrawingFormat](ACadSharp.Entities.ProxyEntity.DrawingFormat) | Object drawing format when it becomes a proxy: <br />
Low word is AcDbDwgVersion. <br />
High word is MaintenanceReleaseVersion. | 
| `DxfClass` | [DxfClass](ACadSharp.Entities.ProxyEntity.DxfClass) |  | 
| `Int32` | [MaintenanceVersion](ACadSharp.Entities.ProxyEntity.MaintenanceVersion) |  | 
| `String` | [ObjectName](ACadSharp.Entities.ProxyEntity.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.ProxyEntity.ObjectType) |  | 
| `Boolean` | [OriginalDataFormatDxf](ACadSharp.Entities.ProxyEntity.OriginalDataFormatDxf) | Original custom object data format. | 
| `Int32` | [ProxyClassId](ACadSharp.Entities.ProxyEntity.ProxyClassId) | Proxy object class ID. | 
| `String` | [SubclassMarker](ACadSharp.Entities.ProxyEntity.SubclassMarker) |  | 
| `ACadVersion` | [Version](ACadSharp.Entities.ProxyEntity.Version) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.ProxyEntity.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.ProxyEntity.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

