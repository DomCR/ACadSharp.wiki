# Insert Class

Represents a <see cref="T:ACadSharp.Entities.Insert" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityInsert" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Insert" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Insert
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `SeqendCollection<AttributeEntity>` | [Attributes](ACadSharp.Entities.Insert.Attributes) | Attributes from the block reference | 
| `BlockRecord` | [Block](ACadSharp.Entities.Insert.Block) | Gets the insert block definition. | 
| `UInt16` | [ColumnCount](ACadSharp.Entities.Insert.ColumnCount) | Column count | 
| `Double` | [ColumnSpacing](ACadSharp.Entities.Insert.ColumnSpacing) | Column spacing | 
| `Boolean` | [HasAttributes](ACadSharp.Entities.Insert.HasAttributes) | True if the insert has attribute entities in it | 
| `Boolean` | [HasDynamicSubclass](ACadSharp.Entities.Insert.HasDynamicSubclass) |  | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.Insert.InsertPoint) | A 3D WCS coordinate representing the insertion or origin point. | 
| `Boolean` | [IsMultiple](ACadSharp.Entities.Insert.IsMultiple) | Specifies the rotation angle for the object. | 
| `XYZ` | [Normal](ACadSharp.Entities.Insert.Normal) | Specifies the three-dimensional normal unit vector for the object. | 
| `String` | [ObjectName](ACadSharp.Entities.Insert.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Insert.ObjectType) |  | 
| `Double` | [Rotation](ACadSharp.Entities.Insert.Rotation) | Specifies the rotation angle for the object. | 
| `UInt16` | [RowCount](ACadSharp.Entities.Insert.RowCount) | Row count | 
| `Double` | [RowSpacing](ACadSharp.Entities.Insert.RowSpacing) | Row spacing | 
| `SpatialFilter` | [SpatialFilter](ACadSharp.Entities.Insert.SpatialFilter) | Gets or set the spatial filter entry for this <see cref="T:ACadSharp.Entities.Insert" /> entity. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Insert.SubclassMarker) |  | 
| `Double` | [XScale](ACadSharp.Entities.Insert.XScale) | X scale factor. | 
| `Double` | [YScale](ACadSharp.Entities.Insert.YScale) | Y scale factor. | 
| `Double` | [ZScale](ACadSharp.Entities.Insert.ZScale) | Z scale factor. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Insert.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Insert.Clone) |  | 
| `IEnumerable<Entity>` | [Explode](ACadSharp.Entities.Insert.Explode) | Explodes the current insert. | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Insert.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Transform` | [GetTransform](ACadSharp.Entities.Insert.GetTransform) | Get the transform that will be applied to the entities in the <see cref="T:ACadSharp.Tables.BlockRecord" /> when this entity is processed. | 
| `Void` | [UpdateAttributes](ACadSharp.Entities.Insert.UpdateAttributes) | Updates all attribute definitions contained in the block reference as <see cref="T:ACadSharp.Entities.AttributeDefinition" /> entities in the insert. | 

