# GeoData Class

Represents a <see cref="T:ACadSharp.Objects.GeoData" /> object

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectGeoData" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.GeoData" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class GeoData
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [CoordinateProjectionRadius](ACadSharp.Objects.GeoData.CoordinateProjectionRadius) | Coordinate projection radius. | 
| `DesignCoordinatesType` | [CoordinatesType](ACadSharp.Objects.GeoData.CoordinatesType) | Type of design coordinates. | 
| `String` | [CoordinateSystemDefinition](ACadSharp.Objects.GeoData.CoordinateSystemDefinition) | Coordinate system definition string. | 
| `XYZ` | [DesignPoint](ACadSharp.Objects.GeoData.DesignPoint) | Design point, reference point in WCS coordinates. | 
| `Boolean` | [EnableSeaLevelCorrection](ACadSharp.Objects.GeoData.EnableSeaLevelCorrection) | Bool flag specifying whether to do sea level correction. | 
| `List<GeoMeshFace>` | [Faces](ACadSharp.Objects.GeoData.Faces) | Faces. | 
| `String` | [GeoRssTag](ACadSharp.Objects.GeoData.GeoRssTag) | GeoRSS tag. | 
| `UnitsType` | [HorizontalUnits](ACadSharp.Objects.GeoData.HorizontalUnits) | Horizontal units. | 
| `Double` | [HorizontalUnitScale](ACadSharp.Objects.GeoData.HorizontalUnitScale) | Horizontal unit scale, factor which converts horizontal design coordinates to meters by multiplication. | 
| `BlockRecord` | [HostBlock](ACadSharp.Objects.GeoData.HostBlock) | Host block table record. | 
| `XY` | [NorthDirection](ACadSharp.Objects.GeoData.NorthDirection) | North direction vector. | 
| `String` | [ObjectName](ACadSharp.Objects.GeoData.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.GeoData.ObjectType) |  | 
| `String` | [ObservationCoverageTag](ACadSharp.Objects.GeoData.ObservationCoverageTag) | Observation coverage tag. | 
| `String` | [ObservationFromTag](ACadSharp.Objects.GeoData.ObservationFromTag) | Observation from tag. | 
| `String` | [ObservationToTag](ACadSharp.Objects.GeoData.ObservationToTag) | Observation to tag. | 
| `List<GeoMeshPoint>` | [Points](ACadSharp.Objects.GeoData.Points) | Geo-Mesh points. | 
| `XYZ` | [ReferencePoint](ACadSharp.Objects.GeoData.ReferencePoint) | Reference point in coordinate system coordinates, valid only when coordinate type is Local Grid. | 
| `ScaleEstimationType` | [ScaleEstimationMethod](ACadSharp.Objects.GeoData.ScaleEstimationMethod) | Scale estimation method. | 
| `Double` | [SeaLevelElevation](ACadSharp.Objects.GeoData.SeaLevelElevation) | Sea level elevation. | 
| `String` | [SubclassMarker](ACadSharp.Objects.GeoData.SubclassMarker) |  | 
| `XYZ` | [UpDirection](ACadSharp.Objects.GeoData.UpDirection) | Up direction. | 
| `Double` | [UserSpecifiedScaleFactor](ACadSharp.Objects.GeoData.UserSpecifiedScaleFactor) | User specified scale factor. | 
| `GeoDataVersion` | [Version](ACadSharp.Objects.GeoData.Version) | AcDbGeoData Object version. | 
| `UnitsType` | [VerticalUnits](ACadSharp.Objects.GeoData.VerticalUnits) | Vertical units. | 
| `Double` | [VerticalUnitScale](ACadSharp.Objects.GeoData.VerticalUnitScale) | Vertical unit scale, factor which converts vertical design coordinates to meters by multiplication. | 

