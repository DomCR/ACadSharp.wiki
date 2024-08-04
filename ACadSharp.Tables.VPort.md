# VPort Class

Represents a <see cref="T:ACadSharp.Tables.VPort" /> table entry

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableVport" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.VPort" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class VPort
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Color` | [AmbientColor](ACadSharp.Tables.VPort.AmbientColor) | Ambient color(only output when non-black) | 
| `Double` | [AspectRatio](ACadSharp.Tables.VPort.AspectRatio) | Aspect ratio | 
| `Double` | [BackClippingPlane](ACadSharp.Tables.VPort.BackClippingPlane) | Back clipping plane(offset from target point) | 
| `UCS` | [BaseUcs](ACadSharp.Tables.VPort.BaseUcs) | Base Ucs | 
| `XY` | [BottomLeft](ACadSharp.Tables.VPort.BottomLeft) | Lower-left corner of viewport | 
| `Double` | [Brightness](ACadSharp.Tables.VPort.Brightness) | Brightness | 
| `XY` | [Center](ACadSharp.Tables.VPort.Center) | View center point(in DCS) | 
| `Int16` | [CircleZoomPercent](ACadSharp.Tables.VPort.CircleZoomPercent) | Circle sides | 
| `Double` | [Contrast](ACadSharp.Tables.VPort.Contrast) | Contrast | 
| `DefaultLightingType` | [DefaultLighting](ACadSharp.Tables.VPort.DefaultLighting) | Default Lighting type | 
| `XYZ` | [Direction](ACadSharp.Tables.VPort.Direction) | View direction from target point(in WCS) | 
| `Double` | [Elevation](ACadSharp.Tables.VPort.Elevation) | Elevation | 
| `Double` | [FrontClippingPlane](ACadSharp.Tables.VPort.FrontClippingPlane) | Front clipping plane(offset from target point) | 
| `GridFlags` | [GridFlags](ACadSharp.Tables.VPort.GridFlags) | Grid flags | 
| `XY` | [GridSpacing](ACadSharp.Tables.VPort.GridSpacing) | Grid spacing X and Y | 
| `Boolean` | [IsometricSnap](ACadSharp.Tables.VPort.IsometricSnap) | Snap style | 
| `Double` | [LensLength](ACadSharp.Tables.VPort.LensLength) | Lens length | 
| `Int16` | [MinorGridLinesPerMajorGridLine](ACadSharp.Tables.VPort.MinorGridLinesPerMajorGridLine) | Major grid lines | 
| `UCS` | [NamedUcs](ACadSharp.Tables.VPort.NamedUcs) | Named Ucs | 
| `String` | [ObjectName](ACadSharp.Tables.VPort.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.VPort.ObjectType) |  | 
| `XYZ` | [Origin](ACadSharp.Tables.VPort.Origin) | UCS origin | 
| `OrthographicType` | [OrthographicType](ACadSharp.Tables.VPort.OrthographicType) | Orthographic type of UCS | 
| `RenderMode` | [RenderMode](ACadSharp.Tables.VPort.RenderMode) | Render mode | 
| `Boolean` | [ShowGrid](ACadSharp.Tables.VPort.ShowGrid) | Grid on/off | 
| `XY` | [SnapBasePoint](ACadSharp.Tables.VPort.SnapBasePoint) | Snap base point(in DCS) | 
| `Int16` | [SnapIsoPair](ACadSharp.Tables.VPort.SnapIsoPair) | Snap style | 
| `Boolean` | [SnapOn](ACadSharp.Tables.VPort.SnapOn) | Snap on/off | 
| `Double` | [SnapRotation](ACadSharp.Tables.VPort.SnapRotation) | Snap rotation angle | 
| `XY` | [SnapSpacing](ACadSharp.Tables.VPort.SnapSpacing) | Snap spacing X and Y | 
| `String` | [SubclassMarker](ACadSharp.Tables.VPort.SubclassMarker) |  | 
| `XYZ` | [Target](ACadSharp.Tables.VPort.Target) | View target point(in WCS) | 
| `XY` | [TopRight](ACadSharp.Tables.VPort.TopRight) | Upper-right corner of viewport | 
| `Double` | [TwistAngle](ACadSharp.Tables.VPort.TwistAngle) | View twist angle | 
| `UscIconType` | [UcsIconDisplay](ACadSharp.Tables.VPort.UcsIconDisplay) | UCSICON setting | 
| `Boolean` | [UseDefaultLighting](ACadSharp.Tables.VPort.UseDefaultLighting) | Default Lighting On flag | 
| `Double` | [ViewHeight](ACadSharp.Tables.VPort.ViewHeight) | View height | 
| `ViewModeType` | [ViewMode](ACadSharp.Tables.VPort.ViewMode) | View mode(see VIEWMODE system variable) | 
| `VisualStyle` | [VisualStyle](ACadSharp.Tables.VPort.VisualStyle) | Visual style object (optional) | 
| `XYZ` | [XAxis](ACadSharp.Tables.VPort.XAxis) | UCS X-axis | 
| `XYZ` | [YAxis](ACadSharp.Tables.VPort.YAxis) | UCS Y-axis | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Tables.VPort.Clone) |  | 

