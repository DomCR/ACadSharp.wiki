# PolyfaceMesh Class

Represents a <see cref="T:ACadSharp.Entities.PolyfaceMesh" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityPolyline" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.PolyfaceMesh" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class PolyfaceMesh
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObjectCollection<VertexFaceRecord>` | [Faces](ACadSharp.Entities.PolyfaceMesh.Faces) | Face records with the triangle indexes. | 
| `String` | [ObjectName](ACadSharp.Entities.PolyfaceMesh.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.PolyfaceMesh.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.PolyfaceMesh.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Entities.PolyfaceMesh.Clone) |  | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.PolyfaceMesh.Explode) | Explodes the polyline into a collection of entities formed by <see cref="T:ACadSharp.Entities.Line" /> and <see cref="T:ACadSharp.Entities.Arc" />. | 

