# Group Class

Represents a <see cref="T:ACadSharp.Objects.Group" /> object.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableGroup" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Group" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Group
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [Description](ACadSharp.Objects.Group.Description) | Group description. | 
| `IEnumerable<Entity>` | [Entities](ACadSharp.Objects.Group.Entities) | Entities in this group. | 
| `Boolean` | [IsUnnamed](ACadSharp.Objects.Group.IsUnnamed) | If the group has an automatic generated name. | 
| `String` | [ObjectName](ACadSharp.Objects.Group.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.Group.ObjectType) |  | 
| `Boolean` | [Selectable](ACadSharp.Objects.Group.Selectable) | If the group is selectable. | 
| `String` | [SubclassMarker](ACadSharp.Objects.Group.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(ACadSharp.Entities.Entity)](ACadSharp.Objects.Group.Add(ACadSharp.Entities.Entity)) | Add an entity to the group. | 
| `Void` | [AddRange(System.Collections.Generic.IEnumerable{ACadSharp.Entities.Entity})](ACadSharp.Objects.Group.AddRange(System.Collections.Generic.IEnumerable{ACadSharp.Entities.Entity})) | Add multiple entities into the group. | 
| `Void` | [Clear](ACadSharp.Objects.Group.Clear) | Removes all entities in the group. | 
| `CadObject` | [Clone](ACadSharp.Objects.Group.Clone) |  | 
| `Boolean` | [Remove(ACadSharp.Entities.Entity)](ACadSharp.Objects.Group.Remove(ACadSharp.Entities.Entity)) | Removes the entity from the group. | 

