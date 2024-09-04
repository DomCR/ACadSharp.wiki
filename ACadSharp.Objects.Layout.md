# Layout Class

Represents a <see cref="T:ACadSharp.Objects.Layout" /> object.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.ObjectLayout" />. <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Layout" />.

## Definition

**Namespace:** [ACadSharp.Objects](ACadSharp.Objects)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Layout
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `BlockRecord` | [AssociatedBlock](ACadSharp.Objects.Layout.AssociatedBlock) | The associated paper space block table record. | 
| `UCS` | [BaseUCS](ACadSharp.Objects.Layout.BaseUCS) | UCSTableRecord of base UCS if UCS is orthographic (<see cref="P:ACadSharp.Objects.Layout.UcsOrthographicType" /> is non-zero). | 
| `Double` | [Elevation](ACadSharp.Objects.Layout.Elevation) | Layout elevation. | 
| `XYZ` | [InsertionBasePoint](ACadSharp.Objects.Layout.InsertionBasePoint) | Insertion base point for this layout(defined by INSBASE while this layout is current). | 
| `Boolean` | [IsPaperSpace](ACadSharp.Objects.Layout.IsPaperSpace) | If true, the layout is a paper space. | 
| `LayoutFlags` | [LayoutFlags](ACadSharp.Objects.Layout.LayoutFlags) | Layout flags. | 
| `XYZ` | [MaxExtents](ACadSharp.Objects.Layout.MaxExtents) | Maximum extents for this layout(defined by EXTMAX while this layout is current). | 
| `XY` | [MaxLimits](ACadSharp.Objects.Layout.MaxLimits) | Maximum limits for this layout(defined by LIMMAX while this layout is current). | 
| `XYZ` | [MinExtents](ACadSharp.Objects.Layout.MinExtents) | Minimum extents for this layout(defined by EXTMIN while this layout is current). | 
| `XY` | [MinLimits](ACadSharp.Objects.Layout.MinLimits) | Minimum limits for this layout (defined by LIMMIN while this layout is current). | 
| `String` | [Name](ACadSharp.Objects.Layout.Name) | Layout name. | 
| `String` | [ObjectName](ACadSharp.Objects.Layout.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Objects.Layout.ObjectType) |  | 
| `XYZ` | [Origin](ACadSharp.Objects.Layout.Origin) | UCS origin. | 
| `String` | [SubclassMarker](ACadSharp.Objects.Layout.SubclassMarker) |  | 
| `Int32` | [TabOrder](ACadSharp.Objects.Layout.TabOrder) | Tab order. This number is an ordinal indicating this layout's ordering in the tab control that is attached to the drawing window. Note that the “Model” tab always appears as the first tab regardless of its tab order. | 
| `UCS` | [UCS](ACadSharp.Objects.Layout.UCS) | UCS Table Record if UCS is a named UCS. | 
| `OrthographicType` | [UcsOrthographicType](ACadSharp.Objects.Layout.UcsOrthographicType) | Orthographic type of UCS. | 
| `Viewport` | [Viewport](ACadSharp.Objects.Layout.Viewport) | Viewport that was last active in this layout when the layout was current. | 
| `IEnumerable<Viewport>` | [Viewports](ACadSharp.Objects.Layout.Viewports) |  | 
| `XYZ` | [XAxis](ACadSharp.Objects.Layout.XAxis) | UCS X-axis. | 
| `XYZ` | [YAxis](ACadSharp.Objects.Layout.YAxis) | UCS Y-axis. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Objects.Layout.Clone) |  | 
| `String` | [ToString](ACadSharp.Objects.Layout.ToString) |  | 

