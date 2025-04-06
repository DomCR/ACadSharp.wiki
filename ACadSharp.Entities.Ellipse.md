# Ellipse Class

Represents a <see cref="T:ACadSharp.Entities.Ellipse" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityEllipse" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Ellipse" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Ellipse
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Center](ACadSharp.Entities.Ellipse.Center) | Center point (in WCS). | 
| `Double` | [EndParameter](ACadSharp.Entities.Ellipse.EndParameter) | End parameter. | 
| `XYZ` | [EndPoint](ACadSharp.Entities.Ellipse.EndPoint) | Endpoint of major axis, relative to the center (in WCS). | 
| `Boolean` | [IsFullEllipse](ACadSharp.Entities.Ellipse.IsFullEllipse) | Flag that indicates weather this ellipse is closed or not. | 
| `Double` | [MajorAxis](ACadSharp.Entities.Ellipse.MajorAxis) | Length of the major axis. | 
| `Double` | [MinorAxis](ACadSharp.Entities.Ellipse.MinorAxis) | Length of the minor axis. | 
| `XYZ` | [Normal](ACadSharp.Entities.Ellipse.Normal) | Extrusion direction. | 
| `String` | [ObjectName](ACadSharp.Entities.Ellipse.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Ellipse.ObjectType) |  | 
| `Double` | [RadiusRatio](ACadSharp.Entities.Ellipse.RadiusRatio) | Ratio of minor axis to major axis. | 
| `Double` | [Rotation](ACadSharp.Entities.Ellipse.Rotation) | Rotation of the major axis from the world X axis. | 
| `Double` | [StartParameter](ACadSharp.Entities.Ellipse.StartParameter) | Start parameter. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Ellipse.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Ellipse.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Ellipse.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Ellipse.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `XY` | [PolarCoordinateRelativeToCenter(System.Double)](ACadSharp.Entities.Ellipse.PolarCoordinateRelativeToCenter(System.Double)) | Calculate the local point on the ellipse for a given angle relative to the center. | 
| `List<XY>` | [PolygonalVertexes(System.Int32)](ACadSharp.Entities.Ellipse.PolygonalVertexes(System.Int32)) | Converts the ellipse in a list of vertexes. | 

