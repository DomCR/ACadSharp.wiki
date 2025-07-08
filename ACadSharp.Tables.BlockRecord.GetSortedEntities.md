# GetSortedEntities Method

Get the entities in this block record sorted by it's handle and the sorter assigned if is present.

## Remarks

If the record is not in a document the entities will not be sorted unless there is a
<see cref="P:ACadSharp.Tables.BlockRecord.SortEntitiesTable" /> assigned to the block.

## Definition

**Namespace:** [ACadSharp.Tables.BlockRecord](ACadSharp.Tables.BlockRecord)

**C#**

```C#
public IEnumerable<Entity> GetSortedEntities
```

### Return Value

IEnumerable<Entity>

