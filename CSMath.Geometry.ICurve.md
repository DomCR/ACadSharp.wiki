# ICurve Class



## Definition

**Namespace:** [CSMath.Geometry](CSMath.Geometry)

**C#**

```C#
public interface ICurve
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Center](CSMath.Geometry.ICurve.Center) |             Specifies the center of the curve. | 
| `Double` | [RadiusRatio](CSMath.Geometry.ICurve.RadiusRatio) | Ratio of minor axis to major axis. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [PolarCoordinateRelativeToCenter(System.Double)](CSMath.Geometry.ICurve.PolarCoordinateRelativeToCenter(System.Double)) | Calculate the local point on the curve for a given angle relative to the center. | 
| `List<XYZ>` | [PolygonalVertexes(System.Int32)](CSMath.Geometry.ICurve.PolygonalVertexes(System.Int32)) | Converts the curve in a list of vertexes. | 

