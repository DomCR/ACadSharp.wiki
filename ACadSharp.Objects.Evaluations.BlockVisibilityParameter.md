# BlockVisibilityParameter Class

Represents a BLOCKVISIBILITYPARAMETER object, in AutoCAD used to
control the visibility state of entities in a dynamic block.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectBlockVisibilityParameter" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.BlockVisibilityParameter" />

## Definition

**Namespace:** [ACadSharp.Objects.Evaluations](ACadSharp.Objects.Evaluations)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class BlockVisibilityParameter
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [Description](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.Description) | Visibility parameter description. | 
| `List<Entity>` | [Entities](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.Entities) | Gets the list of all <see cref="T:ACadSharp.Entities.Entity" /> objects of the dynamic block
this <see cref="T:ACadSharp.Objects.Evaluations.BlockVisibilityParameter" /> is associated with. | 
| `String` | [Name](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.Name) | Visibility parameter name. | 
| `String` | [ObjectName](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.ObjectName) |  | 
| `List<State>` | [States](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.States) | Gets the list of states each containing a 2 subsets of <see cref="T:ACadSharp.Entities.Entity" /> <br />
Objects must belong to the dynamic <see cref="T:ACadSharp.Objects.Evaluations.BlockVisibilityParameter" /> associated with. | 
| `String` | [SubclassMarker](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Objects.Evaluations.BlockVisibilityParameter.Clone) |  | 

