# Hatch Class

Represents a <see cref="T:ACadSharp.Entities.Hatch" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityHatch" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Hatch" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Hatch
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [Elevation](ACadSharp.Entities.Hatch.Elevation) | The current elevation of the object. | 
| `HatchGradientPattern` | [GradientColor](ACadSharp.Entities.Hatch.GradientColor) | Gradient color pattern, if exists. | 
| `Boolean` | [IsAssociative](ACadSharp.Entities.Hatch.IsAssociative) | Associativity flag. | 
| `Boolean` | [IsDouble](ACadSharp.Entities.Hatch.IsDouble) | Hatch pattern double flag (pattern fill only) | 
| `Boolean` | [IsSolid](ACadSharp.Entities.Hatch.IsSolid) | Solid fill flag | 
| `XYZ` | [Normal](ACadSharp.Entities.Hatch.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Hatch.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Hatch.ObjectType) |  | 
| `List<BoundaryPath>` | [Paths](ACadSharp.Entities.Hatch.Paths) | Boundary paths (loops). | 
| `HatchPattern` | [Pattern](ACadSharp.Entities.Hatch.Pattern) | Pattern of this hatch. | 
| `Double` | [PatternAngle](ACadSharp.Entities.Hatch.PatternAngle) | Hatch pattern angle (pattern fill only). | 
| `Double` | [PatternScale](ACadSharp.Entities.Hatch.PatternScale) | Hatch pattern scale or spacing(pattern fill only). | 
| `HatchPatternType` | [PatternType](ACadSharp.Entities.Hatch.PatternType) | Hatch pattern type | 
| `Double` | [PixelSize](ACadSharp.Entities.Hatch.PixelSize) | Pixel size used to determine the density to perform various intersection and ray casting operations in hatch pattern computation for associative hatches and hatches created with the Flood method of hatching | 
| `List<XY>` | [SeedPoints](ACadSharp.Entities.Hatch.SeedPoints) | Seed points codes (in OCS) | 
| `HatchStyleType` | [Style](ACadSharp.Entities.Hatch.Style) | Hatch style. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Hatch.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Hatch.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Hatch.Clone) |  | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.Hatch.Explode) | Explode the hatch edges into the equivalent entities. | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Hatch.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

