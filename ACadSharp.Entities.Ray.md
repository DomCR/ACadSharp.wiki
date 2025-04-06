# Ray Class

Represents a <see cref="T:ACadSharp.Entities.Ray" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityRay" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Ray" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Ray
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Direction](ACadSharp.Entities.Ray.Direction) | Unit direction vector(in WCS). | 
| `String` | [ObjectName](ACadSharp.Entities.Ray.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Ray.ObjectType) |  | 
| `XYZ` | [StartPoint](ACadSharp.Entities.Ray.StartPoint) | Start point(in WCS). | 
| `String` | [SubclassMarker](ACadSharp.Entities.Ray.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Ray.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Ray.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

