# IEntity Class



## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
public interface IEntity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Color` | [Color](ACadSharp.Entities.IEntity.Color) | The True Color object of the object. | 
| `Boolean` | [IsInvisible](ACadSharp.Entities.IEntity.IsInvisible) | Specifies the visibility of an object or the application. | 
| `Layer` | [Layer](ACadSharp.Entities.IEntity.Layer) | Specifies the layer for an object. | 
| `LineType` | [LineType](ACadSharp.Entities.IEntity.LineType) | Linetype name (present if not BYLAYER).
The special name BYBLOCK indicates a floating linetype (optional) | 
| `Double` | [LineTypeScale](ACadSharp.Entities.IEntity.LineTypeScale) | Linetype scale for this entity. | 
| `LineWeightType` | [LineWeight](ACadSharp.Entities.IEntity.LineWeight) | Specifies the lineweight of an individual object or the default lineweight for the drawing. | 
| `Material` | [Material](ACadSharp.Entities.IEntity.Material) | Material object (present if not BYLAYER) | 
| `Transparency` | [Transparency](ACadSharp.Entities.IEntity.Transparency) | Transparency value. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Color` | [GetActiveColor](ACadSharp.Entities.IEntity.GetActiveColor) | Get the active color for the entity, process the colors like <see cref="P:ACadSharp.Color.ByBlock" /> and <see cref="P:ACadSharp.Color.ByLayer" />. | 
| `LineType` | [GetActiveLineType](ACadSharp.Entities.IEntity.GetActiveLineType) |  | 
| `LineWeightType` | [GetActiveLineWeightType](ACadSharp.Entities.IEntity.GetActiveLineWeightType) | Get the active line weight for the entity, process the line weights like <see cref="F:ACadSharp.LineWeightType.ByBlock" /> and <see cref="F:ACadSharp.LineWeightType.ByLayer" />. | 
| `Void` | [MatchProperties(ACadSharp.Entities.IEntity)](ACadSharp.Entities.IEntity.MatchProperties(ACadSharp.Entities.IEntity)) | Match the properties of this entity with another entity. | 

