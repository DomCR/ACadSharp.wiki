# Vertex Class

Represents a base type for Vertex entities

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfSubClassAttribute
public abstractclass Vertex
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [Bulge](ACadSharp.Entities.Vertex.Bulge) | The bulge is the tangent of one fourth the included angle for an arc segment, made negative if the arc goes clockwise from the start point to the endpoint.A bulge of 0 indicates a straight segment, and a bulge of 1 is a semicircle | 
| `Double` | [CurveTangent](ACadSharp.Entities.Vertex.CurveTangent) | Curve fit tangent direction | 
| `Double` | [EndWidth](ACadSharp.Entities.Vertex.EndWidth) | Ending width | 
| `VertexFlags` | [Flags](ACadSharp.Entities.Vertex.Flags) | Vertex flags | 
| `Int32` | [Id](ACadSharp.Entities.Vertex.Id) | Vertex identifier | 
| `XYZ` | [Location](ACadSharp.Entities.Vertex.Location) | Location point (in OCS when 2D, and WCS when 3D) | 
| `String` | [ObjectName](ACadSharp.Entities.Vertex.ObjectName) |  | 
| `Double` | [StartWidth](ACadSharp.Entities.Vertex.StartWidth) | Starting width | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Vertex.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Vertex.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

