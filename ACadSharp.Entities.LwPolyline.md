# LwPolyline Class

Represents a <see cref="T:ACadSharp.Entities.LwPolyline" /> entity

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityLwPolyline" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.LwPolyline" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class LwPolyline
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [ConstantWidth](ACadSharp.Entities.LwPolyline.ConstantWidth) | Constant width | 
| `Double` | [Elevation](ACadSharp.Entities.LwPolyline.Elevation) | The current elevation of the object. | 
| `LwPolylineFlags` | [Flags](ACadSharp.Entities.LwPolyline.Flags) | Polyline flags. | 
| `Boolean` | [IsClosed](ACadSharp.Entities.LwPolyline.IsClosed) | Indicates that the polyline is closed. | 
| `XYZ` | [Normal](ACadSharp.Entities.LwPolyline.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.LwPolyline.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.LwPolyline.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.LwPolyline.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.LwPolyline.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 
| `List<Vertex>` | [Vertices](ACadSharp.Entities.LwPolyline.Vertices) | Vertices that form this LwPolyline | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.LwPolyline.ApplyTransform(CSMath.Transform)) |  | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.LwPolyline.Explode) | Explodes the polyline into a collection of entities formed by <see cref="T:ACadSharp.Entities.Line" /> and <see cref="T:ACadSharp.Entities.Arc" />. | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.LwPolyline.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

