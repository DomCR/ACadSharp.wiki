# BlockVisibilityParameter Class

Represents a BLOCKVISIBILITYPARAMETER object, in AutoCAD used to
control the visibility state of entities in a dynamic block.

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
public class BlockVisibilityParameter
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [BasePosition](ACadSharp.Objects.BlockVisibilityParameter.BasePosition) | Gets a position presumably used to display a triangle-button in AutoCAD open
a dialog to select the subblock that is to be set visible. | 
| `String` | [Description](ACadSharp.Objects.BlockVisibilityParameter.Description) | Gets a description presumably for the dialog to select the subblock that is to be set visible. | 
| `IList<Entity>` | [Entities](ACadSharp.Objects.BlockVisibilityParameter.Entities) | Gets the list of all <see cref="T:ACadSharp.Entities.Entity" /> objects of the dynamic block
this <see cref="T:ACadSharp.Objects.BlockVisibilityParameter" /> is associated with. | 
| `Int32` | [L91](ACadSharp.Objects.BlockVisibilityParameter.L91) | Unknown | 
| `String` | [Name](ACadSharp.Objects.BlockVisibilityParameter.Name) | Gets a title for the dialog to select the subblock that is to be set visible. | 
| `String` | [ObjectName](ACadSharp.Objects.BlockVisibilityParameter.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.BlockVisibilityParameter.ObjectType) |  | 
| `String` | [ParameterType](ACadSharp.Objects.BlockVisibilityParameter.ParameterType) | Gets a text presumably describing the purpose of this <see cref="T:ACadSharp.Objects.BlockVisibilityParameter" />. | 
| `IList<SubBlock>` | [SubBlocks](ACadSharp.Objects.BlockVisibilityParameter.SubBlocks) | Gets the list of subblocks each containing a subset of the <see cref="T:ACadSharp.Entities.Entity" />
objects of the dynamic block this <see cref="T:ACadSharp.Objects.BlockVisibilityParameter" />
is associated with. | 
| `String` | [SubclassMarker](ACadSharp.Objects.BlockVisibilityParameter.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Objects.BlockVisibilityParameter.Clone) |  | 

