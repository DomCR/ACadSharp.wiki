# Block Class

Represents a <see cref="T:ACadSharp.Blocks.Block" /> entity

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.Block" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.BlockBegin" />

## Definition

**Namespace:** [ACadSharp.Blocks](ACadSharp.Blocks)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Block
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [BasePoint](ACadSharp.Blocks.Block.BasePoint) | Specifies the insert point of the block. | 
| `BlockRecord` | [BlockOwner](ACadSharp.Blocks.Block.BlockOwner) | Block record that owns this entity | 
| `String` | [Comments](ACadSharp.Blocks.Block.Comments) | Specifies the comments for the block or drawing. | 
| `BlockTypeFlags` | [Flags](ACadSharp.Blocks.Block.Flags) | Block active flags. | 
| `String` | [Name](ACadSharp.Blocks.Block.Name) | Specifies the name of the object. | 
| `String` | [ObjectName](ACadSharp.Blocks.Block.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Blocks.Block.ObjectType) |  | 
| `String` | [SubclassMarker](ACadSharp.Blocks.Block.SubclassMarker) |  | 
| `String` | [XRefPath](ACadSharp.Blocks.Block.XRefPath) | Gets the path of the block, document, application, or external reference. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Blocks.Block.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Blocks.Block.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Blocks.Block.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

