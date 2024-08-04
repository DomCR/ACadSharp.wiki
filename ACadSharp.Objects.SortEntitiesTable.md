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
| `IEnumerable<Sorter>` | [Sorters](ACadSharp.Objects.SortEntitiesTable.Sorters) | List of the <see cref="P:ACadSharp.Objects.SortEntitiesTable.BlockOwner" /> entities sorted. | 
| `String` | [SubclassMarker](ACadSharp.Objects.SortEntitiesTable.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [AddEntity(ACadSharp.Entities.Entity, System.Nullable{System.UInt64})](ACadSharp.Objects.SortEntitiesTable.AddEntity(ACadSharp.Entities.Entity,_System.Nullable{System.UInt64})) | Sorter attached to an entity. | 

