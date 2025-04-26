# Arc Class

Represents a <see cref="T:ACadSharp.Entities.Arc" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityArc" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Arc" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Arc
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [EndAngle](ACadSharp.Entities.Arc.EndAngle) | The end angle in radians. | 
| `String` | [ObjectName](ACadSharp.Entities.Arc.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Arc.ObjectType) |  | 
| `Double` | [StartAngle](ACadSharp.Entities.Arc.StartAngle) | The start angle in radians. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Arc.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Arc.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Arc.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Void` | [GetEndVertices(CSMath.XYZ@, CSMath.XYZ@)](ACadSharp.Entities.Arc.GetEndVertices(CSMath.XYZ@,_CSMath.XYZ@)) | Process the 2 points limiting the arc segment | 
| `List<XYZ>` | [PolygonalVertexes(System.Int32)](ACadSharp.Entities.Arc.PolygonalVertexes(System.Int32)) | Converts the arc in a list of vertexes. | 

