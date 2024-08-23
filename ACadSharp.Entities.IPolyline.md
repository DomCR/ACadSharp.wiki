# IPolyline Class



## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
public interface IPolyline
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [Elevation](ACadSharp.Entities.IPolyline.Elevation) | The current elevation of the object. | 
| `Boolean` | [IsClosed](ACadSharp.Entities.IPolyline.IsClosed) | Indicates that the polyline is closed. | 
| `XYZ` | [Normal](ACadSharp.Entities.IPolyline.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `Double` | [Thickness](ACadSharp.Entities.IPolyline.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 
| `IEnumerable<IVertex>` | [Vertices](ACadSharp.Entities.IPolyline.Vertices) | Vertices that form the Polyline. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.IPolyline.Explode) | Explodes the polyline into a collection of entities formed by <see cref="T:ACadSharp.Entities.Line" /> and <see cref="T:ACadSharp.Entities.Arc" />. | 

