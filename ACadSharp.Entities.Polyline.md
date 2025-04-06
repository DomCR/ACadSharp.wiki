# Polyline Class

Represents a <see cref="T:ACadSharp.Entities.Polyline" /> entity.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public abstractclass Polyline
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [Elevation](ACadSharp.Entities.Polyline.Elevation) | The current elevation of the object. | 
| `Double` | [EndWidth](ACadSharp.Entities.Polyline.EndWidth) | End width. | 
| `PolylineFlags` | [Flags](ACadSharp.Entities.Polyline.Flags) | Polyline flags. | 
| `Boolean` | [IsClosed](ACadSharp.Entities.Polyline.IsClosed) | Indicates that the polyline is closed. | 
| `XYZ` | [Normal](ACadSharp.Entities.Polyline.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Polyline.ObjectName) |  | 
| `SmoothSurfaceType` | [SmoothSurface](ACadSharp.Entities.Polyline.SmoothSurface) | Curves and smooth surface type. | 
| `Double` | [StartWidth](ACadSharp.Entities.Polyline.StartWidth) | Start width. | 
| `Double` | [Thickness](ACadSharp.Entities.Polyline.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 
| `SeqendCollection<Vertex>` | [Vertices](ACadSharp.Entities.Polyline.Vertices) | Vertices that form this polyline. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Polyline.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Polyline.Clone) |  | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.Polyline.Explode) | Explodes the polyline into a collection of entities formed by <see cref="T:ACadSharp.Entities.Line" /> and <see cref="T:ACadSharp.Entities.Arc" />. | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Polyline.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

