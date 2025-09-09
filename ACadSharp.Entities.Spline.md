# Spline Class

Represents a <see cref="T:ACadSharp.Entities.Spline" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntitySpline" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Spline" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Spline
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `List<XYZ>` | [ControlPoints](ACadSharp.Entities.Spline.ControlPoints) | Number of control points (in WCS). | 
| `Double` | [ControlPointTolerance](ACadSharp.Entities.Spline.ControlPointTolerance) | Control-point tolerance. | 
| `Int32` | [Degree](ACadSharp.Entities.Spline.Degree) | Gets or sets the polynomial degree of the resulting spline. | 
| `XYZ` | [EndTangent](ACadSharp.Entities.Spline.EndTangent) | End tangent—may be omitted in WCS. | 
| `List<XYZ>` | [FitPoints](ACadSharp.Entities.Spline.FitPoints) | Number of fit points (in WCS). | 
| `Double` | [FitTolerance](ACadSharp.Entities.Spline.FitTolerance) | Fit tolerance. | 
| `SplineFlags` | [Flags](ACadSharp.Entities.Spline.Flags) | Spline flags. | 
| `SplineFlags1` | [Flags1](ACadSharp.Entities.Spline.Flags1) | Spline flags1. | 
| `Boolean` | [IsClosed](ACadSharp.Entities.Spline.IsClosed) | Flag whether the spline is closed. | 
| `KnotParameterization` | [KnotParameterization](ACadSharp.Entities.Spline.KnotParameterization) | Knot parameters. | 
| `List<Double>` | [Knots](ACadSharp.Entities.Spline.Knots) | Number of knots. | 
| `Double` | [KnotTolerance](ACadSharp.Entities.Spline.KnotTolerance) | Knot tolerance. | 
| `XYZ` | [Normal](ACadSharp.Entities.Spline.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Spline.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Spline.ObjectType) |  | 
| `XYZ` | [StartTangent](ACadSharp.Entities.Spline.StartTangent) | Start tangent—may be omitted in WCS. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Spline.SubclassMarker) |  | 
| `List<Double>` | [Weights](ACadSharp.Entities.Spline.Weights) | Weight(if not 1); with multiple group pairs, they are present if all are not 1. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Spline.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Spline.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Spline.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `XYZ` | [PointOnSpline(System.Double)](ACadSharp.Entities.Spline.PointOnSpline(System.Double)) | Gets a point on the spline. | 
| `List<XYZ>` | [PolygonalVertexes(System.Int32)](ACadSharp.Entities.Spline.PolygonalVertexes(System.Int32)) | Converts the spline in a list of vertexes. | 
| `Void` | [UpdateFromFitPoints](ACadSharp.Entities.Spline.UpdateFromFitPoints) | Update the Spline control points from the fit points. | 

