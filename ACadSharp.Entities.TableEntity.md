# TableEntity Class

Represents a <see cref="T:ACadSharp.Entities.TableEntity" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityTable" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.TableEntity" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
ObsoleteAttribute
[Obsolete(TableEntity is in a work in progress, is only supported in Dwg and for versions higher than AC1021)]
public class TableEntity
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `List<Column>` | [Columns](ACadSharp.Entities.TableEntity.Columns) | Table columns | 
| `TableContent` | [Content](ACadSharp.Entities.TableEntity.Content) |  | 
| `XYZ` | [HorizontalDirection](ACadSharp.Entities.TableEntity.HorizontalDirection) | Horizontal direction vector | 
| `String` | [ObjectName](ACadSharp.Entities.TableEntity.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.TableEntity.ObjectType) |  | 
| `Boolean` | [OverrideBorderColor](ACadSharp.Entities.TableEntity.OverrideBorderColor) | Flag for an override of border color. | 
| `Boolean` | [OverrideBorderLineWeight](ACadSharp.Entities.TableEntity.OverrideBorderLineWeight) | Flag for an override of border line weight. | 
| `Boolean` | [OverrideBorderVisibility](ACadSharp.Entities.TableEntity.OverrideBorderVisibility) | Flag for an override of border visibility. | 
| `Boolean` | [OverrideFlag](ACadSharp.Entities.TableEntity.OverrideFlag) | Flag for an override. | 
| `List<Row>` | [Rows](ACadSharp.Entities.TableEntity.Rows) | Table rows. | 
| `TableStyle` | [Style](ACadSharp.Entities.TableEntity.Style) | Table Style | 
| `String` | [SubclassMarker](ACadSharp.Entities.TableEntity.SubclassMarker) |  | 
| `Int32` | [ValueFlag](ACadSharp.Entities.TableEntity.ValueFlag) | Flag for table value. | 
| `Int16` | [Version](ACadSharp.Entities.TableEntity.Version) | Table data version | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Entities.TableEntity.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.TableEntity.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `Cell` | [GetCell(System.Int32, System.Int32)](ACadSharp.Entities.TableEntity.GetCell(System.Int32,_System.Int32)) |  | 

