# Polyline2D Class

Represents a <see cref="T:ACadSharp.Entities.Polyline2D" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityPolyline" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Polyline" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Polyline2D
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Polyline2D.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.Polyline2D.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.Polyline2D.Explode) | Explodes the polyline into a collection of entities formed by <see cref="T:ACadSharp.Entities.Line" /> and <see cref="T:ACadSharp.Entities.Arc" />. | 

