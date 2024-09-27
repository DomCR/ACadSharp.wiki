# View Class

Represents a <see cref="T:ACadSharp.Tables.View" /> entry.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableView" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.View" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class View
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [Angle](ACadSharp.Tables.View.Angle) | Twist angle. | 
| `Double` | [BackClipping](ACadSharp.Tables.View.BackClipping) | Back clipping plane (offset from target point). | 
| `XY` | [Center](ACadSharp.Tables.View.Center) | View center point (in DCS) | 
| `XYZ` | [Direction](ACadSharp.Tables.View.Direction) | View direction from target (in WCS) | 
| `Double` | [FrontClipping](ACadSharp.Tables.View.FrontClipping) | Front clipping plane (offset from target point). | 
| `Double` | [Height](ACadSharp.Tables.View.Height) | View height (in DCS). | 
| `Boolean` | [IsPlottable](ACadSharp.Tables.View.IsPlottable) | 1 if the camera is plottable. | 
| `Boolean` | [IsUcsAssociated](ACadSharp.Tables.View.IsUcsAssociated) | 1 if there is a UCS associated to this view; 0 otherwise. | 
| `Double` | [LensLength](ACadSharp.Tables.View.LensLength) | View width (in DCS). | 
| `String` | [ObjectName](ACadSharp.Tables.View.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.View.ObjectType) |  | 
| `RenderMode` | [RenderMode](ACadSharp.Tables.View.RenderMode) | View mode (see VIEWMODE system variable) | 
| `String` | [SubclassMarker](ACadSharp.Tables.View.SubclassMarker) |  | 
| `XYZ` | [Target](ACadSharp.Tables.View.Target) | Target point (in WCS) | 
| `Double` | [UcsElevation](ACadSharp.Tables.View.UcsElevation) | UCS elevation | 
| `XYZ` | [UcsOrigin](ACadSharp.Tables.View.UcsOrigin) | UCS origin | 
| `OrthographicType` | [UcsOrthographicType](ACadSharp.Tables.View.UcsOrthographicType) | Orthographic type of UCS | 
| `XYZ` | [UcsXAxis](ACadSharp.Tables.View.UcsXAxis) | UCS X-axis | 
| `XYZ` | [UcsYAxis](ACadSharp.Tables.View.UcsYAxis) | UCS Y-axis | 
| `ViewModeType` | [ViewMode](ACadSharp.Tables.View.ViewMode) | View mode (see VIEWMODE system variable). | 
| `VisualStyle` | [VisualStyle](ACadSharp.Tables.View.VisualStyle) | Visual style object (optional) | 
| `Double` | [Width](ACadSharp.Tables.View.Width) | View width (in DCS). | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Tables.View.Clone) |  | 

