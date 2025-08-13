# SpatialFilter Class

Represents a <see cref="T:ACadSharp.Objects.SpatialFilter" /> object.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectSpatialFilter" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.SpatialFilter" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class SpatialFilter
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [BackDistance](ACadSharp.Objects.SpatialFilter.BackDistance) | Back clipping plane distance. | 
| `List<XY>` | [BoundaryPoints](ACadSharp.Objects.SpatialFilter.BoundaryPoints) | Clip boundary definition point (in OCS). <br />
Always 2 or more based on an xref scale of 1. | 
| `Boolean` | [ClipBackPlane](ACadSharp.Objects.SpatialFilter.ClipBackPlane) | Back clipping plane flag. | 
| `Boolean` | [ClipFrontPlane](ACadSharp.Objects.SpatialFilter.ClipFrontPlane) | Front clipping plane flag. | 
| `Boolean` | [DisplayBoundary](ACadSharp.Objects.SpatialFilter.DisplayBoundary) | Clip boundary display enabled flag. | 
| `Double` | [FrontDistance](ACadSharp.Objects.SpatialFilter.FrontDistance) | Front clipping plane distance. | 
| `Matrix4` | [InsertTransform](ACadSharp.Objects.SpatialFilter.InsertTransform) |  This matrix transforms points into the coordinate system of the clip boundary. | 
| `Matrix4` | [InverseInsertTransform](ACadSharp.Objects.SpatialFilter.InverseInsertTransform) | This matrix is the inverse of the original block reference (insert entity) transformation.
 The original block reference transformation is the one that is applied to all entities in the block when the block reference is regenerated. | 
| `XYZ` | [Normal](ACadSharp.Objects.SpatialFilter.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Objects.SpatialFilter.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.SpatialFilter.ObjectType) |  | 
| `XYZ` | [Origin](ACadSharp.Objects.SpatialFilter.Origin) | Origin used to define the local coordinate system of the clip boundary. | 
| `String` | [SubclassMarker](ACadSharp.Objects.SpatialFilter.SubclassMarker) |  | 

