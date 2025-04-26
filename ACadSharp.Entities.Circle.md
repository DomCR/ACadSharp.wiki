# Circle Class

Represents a <see cref="T:ACadSharp.Entities.Circle" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityCircle" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Circle" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Circle
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Center](ACadSharp.Entities.Circle.Center) | Specifies the center of an arc, circle, ellipse, view, or viewport. | 
| `XYZ` | [Normal](ACadSharp.Entities.Circle.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Circle.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Circle.ObjectType) |  | 
| `Double` | [Radius](ACadSharp.Entities.Circle.Radius) | Specifies the radius of an arc, circle, or position marker. | 
| `Double` | [RadiusRatio](ACadSharp.Entities.Circle.RadiusRatio) | Ratio of minor axis to major axis. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Circle.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Circle.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Circle.ApplyTransform(CSMath.Transform)) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Circle.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `XYZ` | [PolarCoordinateRelativeToCenter(System.Double)](ACadSharp.Entities.Circle.PolarCoordinateRelativeToCenter(System.Double)) |  | 
| `List<XYZ>` | [PolygonalVertexes(System.Int32)](ACadSharp.Entities.Circle.PolygonalVertexes(System.Int32)) |  | 

