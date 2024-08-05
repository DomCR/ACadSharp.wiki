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
| `XYZ` | [Normal](ACadSharp.Entities.Ellipse.Normal) | Extrusion direction. | 
| `String` | [ObjectName](ACadSharp.Entities.Ellipse.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Ellipse.ObjectType) |  | 
| `Double` | [RadiusRatio](ACadSharp.Entities.Ellipse.RadiusRatio) | Ratio of minor axis to major axis. | 
| `Double` | [StartParameter](ACadSharp.Entities.Ellipse.StartParameter) | Start parameter. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Ellipse.SubclassMarker) |  | 
| `Double` | [Thickness](ACadSharp.Entities.Ellipse.Thickness) | Specifies the distance a 2D object is extruded above or below its elevation. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Ellipse.GetBoundingBox) |  | 

