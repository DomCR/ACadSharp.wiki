# Leader Class

Represents a <see cref="T:ACadSharp.Entities.Leader" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityLeader" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Leader" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Leader
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AnnotationOffset](ACadSharp.Entities.Leader.AnnotationOffset) | Offset of last leader vertex from annotation placement point. | 
| `Boolean` | [ArrowHeadEnabled](ACadSharp.Entities.Leader.ArrowHeadEnabled) | Arrowhead flag. | 
| `Entity` | [AssociatedAnnotation](ACadSharp.Entities.Leader.AssociatedAnnotation) | Hard reference to associated annotation (mtext, tolerance, or insert entity). | 
| `XYZ` | [BlockOffset](ACadSharp.Entities.Leader.BlockOffset) | Offset of last leader vertex from block reference insertion point. | 
| `LeaderCreationType` | [CreationType](ACadSharp.Entities.Leader.CreationType) | Leader creation flag, AssociatedAnnotation type. | 
| `Boolean` | [HasHookline](ACadSharp.Entities.Leader.HasHookline) | Hook line flag. | 
| `HookLineDirection` | [HookLineDirection](ACadSharp.Entities.Leader.HookLineDirection) | Hook line direction. | 
| `XYZ` | [HorizontalDirection](ACadSharp.Entities.Leader.HorizontalDirection) | Horizontal direction for leader. | 
| `XYZ` | [Normal](ACadSharp.Entities.Leader.Normal) | Normal vector. | 
| `String` | [ObjectName](ACadSharp.Entities.Leader.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Leader.ObjectType) |  | 
| `LeaderPathType` | [PathType](ACadSharp.Entities.Leader.PathType) | Leader Path Type. | 
| `DimensionStyle` | [Style](ACadSharp.Entities.Leader.Style) | Dimension Style. | 
| `String` | [SubclassMarker](ACadSharp.Entities.Leader.SubclassMarker) |  | 
| `Double` | [TextHeight](ACadSharp.Entities.Leader.TextHeight) | Text annotation height. | 
| `Double` | [TextWidth](ACadSharp.Entities.Leader.TextWidth) | Text annotation width. | 
| `List<XYZ>` | [Vertices](ACadSharp.Entities.Leader.Vertices) | Vertices in leader. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Leader.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Leader.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Leader.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 

