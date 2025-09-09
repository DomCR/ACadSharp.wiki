# BlockRecord Class

Represents a <see cref="T:ACadSharp.Tables.BlockRecord" /> entry

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableBlockRecord" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.BlockRecord" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class BlockRecord
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `IEnumerable<AttributeDefinition>` | [AttributeDefinitions](ACadSharp.Tables.BlockRecord.AttributeDefinitions) | Attribute definitions in this block | 
| `BlockEnd` | [BlockEnd](ACadSharp.Tables.BlockRecord.BlockEnd) | End block entity for this Block record. | 
| `Block` | [BlockEntity](ACadSharp.Tables.BlockRecord.BlockEntity) | Block entity for this record | 
| `Boolean` | [CanScale](ACadSharp.Tables.BlockRecord.CanScale) | Specifies the scaling allowed for the block. | 
| `CadObjectCollection<Entity>` | [Entities](ACadSharp.Tables.BlockRecord.Entities) | Entities owned by this block. | 
| `EvaluationGraph` | [EvaluationGraph](ACadSharp.Tables.BlockRecord.EvaluationGraph) | Gets the evaluation graph for this block if it has dynamic properties attached to it. | 
| `BlockTypeFlags` | [Flags](ACadSharp.Tables.BlockRecord.Flags) |  | 
| `Boolean` | [HasAttributes](ACadSharp.Tables.BlockRecord.HasAttributes) | Flag indicating if the Block has Attributes attached | 
| `Boolean` | [IsAnonymous](ACadSharp.Tables.BlockRecord.IsAnonymous) | Blocks with the anonymous flag set are managed by this library or the editing software,
this may affect the entities or the block properties. | 
| `Boolean` | [IsDynamic](ACadSharp.Tables.BlockRecord.IsDynamic) | Active flag if it has an <see cref="T:ACadSharp.Objects.Evaluations.EvaluationGraph" /> attached to it with dynamic expressions. | 
| `Boolean` | [IsExplodable](ACadSharp.Tables.BlockRecord.IsExplodable) | Specifies whether the block can be exploded. | 
| `Layout` | [Layout](ACadSharp.Tables.BlockRecord.Layout) | Associated Layout. | 
| `String` | [ObjectName](ACadSharp.Tables.BlockRecord.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.BlockRecord.ObjectType) |  | 
| `Byte[]` | [Preview](ACadSharp.Tables.BlockRecord.Preview) | DXF: Binary data for bitmap preview. | 
| `SortEntitiesTable` | [SortEntitiesTable](ACadSharp.Tables.BlockRecord.SortEntitiesTable) | Sort entities table for this block record. | 
| `BlockRecord` | [Source](ACadSharp.Tables.BlockRecord.Source) | Gets the source block. <br />
Only present if the block is dynamic and is in the same document as its source. | 
| `String` | [SubclassMarker](ACadSharp.Tables.BlockRecord.SubclassMarker) |  | 
| `UnitsType` | [Units](ACadSharp.Tables.BlockRecord.Units) | Block insertion units | 
| `IEnumerable<Viewport>` | [Viewports](ACadSharp.Tables.BlockRecord.Viewports) | ViewPorts attached to this block | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Tables.BlockRecord.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Tables.BlockRecord.Clone) |  | 
| `SortEntitiesTable` | [CreateSortEntitiesTable](ACadSharp.Tables.BlockRecord.CreateSortEntitiesTable) | Create an entity sorter table for this block. | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Tables.BlockRecord.GetBoundingBox) | Get the bounding box for all the entities in the block. | 
| `BoundingBox` | [GetBoundingBox(System.Boolean)](ACadSharp.Tables.BlockRecord.GetBoundingBox(System.Boolean)) | Get the bounding box for all the entities in the block. | 
| `IEnumerable<Entity>` | [GetSortedEntities](ACadSharp.Tables.BlockRecord.GetSortedEntities) | Get the entities in this block record sorted by it's handle and the sorter assigned if is present. | 

