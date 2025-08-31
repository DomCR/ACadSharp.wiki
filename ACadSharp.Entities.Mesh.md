# Mesh Class

Represents a <see cref="T:ACadSharp.Entities.Mesh" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityMesh" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Mesh" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Mesh
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Boolean` | [BlendCrease](ACadSharp.Entities.Mesh.BlendCrease) | Blend Crease flag | 
| `List<Edge>` | [Edges](ACadSharp.Entities.Mesh.Edges) | Edges of level 0 | 
| `List<Int32[]>` | [Faces](ACadSharp.Entities.Mesh.Faces) | Face list of level 0 | 
| `String` | [ObjectName](ACadSharp.Entities.Mesh.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Mesh.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Entities.Mesh.SubclassMarker) |  | 
| `Int32` | [SubdivisionLevel](ACadSharp.Entities.Mesh.SubdivisionLevel) | Number of subdivision level | 
| `Int16` | [Version](ACadSharp.Entities.Mesh.Version) | Version number | 
| `List<XYZ>` | [Vertices](ACadSharp.Entities.Mesh.Vertices) | Vertex count of level 0 | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Mesh.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Mesh.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Mesh.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

