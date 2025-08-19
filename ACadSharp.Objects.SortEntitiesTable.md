# SortEntitiesTable Class

Represents a <see cref="T:ACadSharp.Objects.SortEntitiesTable" /> object

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectSortEntsTable" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.SortentsTable" />

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class SortEntitiesTable
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `BlockRecord` | [BlockOwner](ACadSharp.Objects.SortEntitiesTable.BlockOwner) | Block owner where the table is applied | 
| `String` | [ObjectName](ACadSharp.Objects.SortEntitiesTable.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.SortEntitiesTable.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Objects.SortEntitiesTable.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Add(ACadSharp.Entities.Entity, System.UInt64)](ACadSharp.Objects.SortEntitiesTable.Add(ACadSharp.Entities.Entity,_System.UInt64)) | Sorter attached to an entity. | 
| `Void` | [Clear](ACadSharp.Objects.SortEntitiesTable.Clear) | Removes all elements in the collection. | 
| `CadObject` | [Clone](ACadSharp.Objects.SortEntitiesTable.Clone) |  | 
| `IEnumerator<Sorter>` | [GetEnumerator](ACadSharp.Objects.SortEntitiesTable.GetEnumerator) |  | 
| `UInt64` | [GetSorterHandle(ACadSharp.Entities.Entity)](ACadSharp.Objects.SortEntitiesTable.GetSorterHandle(ACadSharp.Entities.Entity)) | Get the sorter handle of an entity, if is not in the sorter table it will return the entity's handle. | 
| `Boolean` | [Remove(ACadSharp.Entities.Entity)](ACadSharp.Objects.SortEntitiesTable.Remove(ACadSharp.Entities.Entity)) | Removes the first occurrence of a specific object from the sorters table. | 

