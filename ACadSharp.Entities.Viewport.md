# Viewport Class

Represents a <see cref="T:ACadSharp.Entities.Viewport" /> entity.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.EntityViewport" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Viewport" />

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Viewport
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Color` | [AmbientLightColor](ACadSharp.Entities.Viewport.AmbientLightColor) | Ambient light color.Write only if not black color. | 
| `Double` | [BackClipPlane](ACadSharp.Entities.Viewport.BackClipPlane) | Back clip plane Z value. | 
| `Entity` | [Boundary](ACadSharp.Entities.Viewport.Boundary) | Hard-pointer ID/handle to entity that serves as the viewport's clipping boundary (only present if viewport is non-rectangular) | 
| `Double` | [Brightness](ACadSharp.Entities.Viewport.Brightness) | View brightness | 
| `XYZ` | [Center](ACadSharp.Entities.Viewport.Center) | Center point(in WCS). | 
| `Int16` | [CircleZoomPercent](ACadSharp.Entities.Viewport.CircleZoomPercent) | Circle zoom percent | 
| `Double` | [Contrast](ACadSharp.Entities.Viewport.Contrast) | View contrast | 
| `LightingType` | [DefaultLightingType](ACadSharp.Entities.Viewport.DefaultLightingType) | Default lighting type. | 
| `Boolean` | [DisplayUcsIcon](ACadSharp.Entities.Viewport.DisplayUcsIcon) | Display UCS icon at UCS origin flag | 
| `Double` | [Elevation](ACadSharp.Entities.Viewport.Elevation) | Viewport elevation | 
| `Double` | [FrontClipPlane](ACadSharp.Entities.Viewport.FrontClipPlane) | Front clip plane Z value. | 
| `List<Layer>` | [FrozenLayers](ACadSharp.Entities.Viewport.FrozenLayers) | Frozen layer object ID/handle(multiple entries may exist) | 
| `XY` | [GridSpacing](ACadSharp.Entities.Viewport.GridSpacing) | Grid spacing | 
| `Double` | [Height](ACadSharp.Entities.Viewport.Height) | Height in paper space units. | 
| `Int16` | [Id](ACadSharp.Entities.Viewport.Id) | Viewport ID. | 
| `Double` | [LensLength](ACadSharp.Entities.Viewport.LensLength) | Perspective lens length | 
| `Int16` | [MajorGridLineFrequency](ACadSharp.Entities.Viewport.MajorGridLineFrequency) | Frequency of major grid lines compared to minor grid lines | 
| `String` | [ObjectName](ACadSharp.Entities.Viewport.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Entities.Viewport.ObjectType) |  | 
| `RenderMode` | [RenderMode](ACadSharp.Entities.Viewport.RenderMode) | Render mode | 
| `Boolean` | [RepresentsPaper](ACadSharp.Entities.Viewport.RepresentsPaper) | Flag that set for those viewports that represent the paper in the view. | 
| `Scale` | [Scale](ACadSharp.Entities.Viewport.Scale) | Scale assigned for this viewport. | 
| `Double` | [ScaleFactor](ACadSharp.Entities.Viewport.ScaleFactor) | Scale factor applied in this viewport. | 
| `ShadePlotMode` | [ShadePlotMode](ACadSharp.Entities.Viewport.ShadePlotMode) | Orthographic type of UCS | 
| `Double` | [SnapAngle](ACadSharp.Entities.Viewport.SnapAngle) | Snap angle | 
| `XY` | [SnapBase](ACadSharp.Entities.Viewport.SnapBase) | Snap base point | 
| `XY` | [SnapSpacing](ACadSharp.Entities.Viewport.SnapSpacing) | Snap spacing | 
| `ViewportStatusFlags` | [Status](ACadSharp.Entities.Viewport.Status) | Viewport status. | 
| `String` | [StyleSheetName](ACadSharp.Entities.Viewport.StyleSheetName) | Plot style sheet name assigned to this viewport | 
| `String` | [SubclassMarker](ACadSharp.Entities.Viewport.SubclassMarker) |  | 
| `Double` | [TwistAngle](ACadSharp.Entities.Viewport.TwistAngle) | View twist angle | 
| `XYZ` | [UcsOrigin](ACadSharp.Entities.Viewport.UcsOrigin) | UCS origin | 
| `OrthographicType` | [UcsOrthographicType](ACadSharp.Entities.Viewport.UcsOrthographicType) | Orthographic type of UCS | 
| `Boolean` | [UcsPerViewport](ACadSharp.Entities.Viewport.UcsPerViewport) | UCS per viewport flag | 
| `XYZ` | [UcsXAxis](ACadSharp.Entities.Viewport.UcsXAxis) | UCS X-axis | 
| `XYZ` | [UcsYAxis](ACadSharp.Entities.Viewport.UcsYAxis) | UCS Y-axis | 
| `Boolean` | [UseDefaultLighting](ACadSharp.Entities.Viewport.UseDefaultLighting) | Default lighting flag.On when no user lights are specified. | 
| `XY` | [ViewCenter](ACadSharp.Entities.Viewport.ViewCenter) | View center point(in DCS). | 
| `XYZ` | [ViewDirection](ACadSharp.Entities.Viewport.ViewDirection) | View direction vector(in WCS) | 
| `Double` | [ViewHeight](ACadSharp.Entities.Viewport.ViewHeight) | View height(in model space units). | 
| `XYZ` | [ViewTarget](ACadSharp.Entities.Viewport.ViewTarget) | View target point(in WCS) | 
| `Double` | [ViewWidth](ACadSharp.Entities.Viewport.ViewWidth) | View width (in model space units). | 
| `VisualStyle` | [VisualStyle](ACadSharp.Entities.Viewport.VisualStyle) | Visual style | 
| `Double` | [Width](ACadSharp.Entities.Viewport.Width) | Width in paper space units. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [ApplyTransform(CSMath.Transform)](ACadSharp.Entities.Viewport.ApplyTransform(CSMath.Transform)) |  | 
| `CadObject` | [Clone](ACadSharp.Entities.Viewport.Clone) |  | 
| `BoundingBox` | [GetBoundingBox](ACadSharp.Entities.Viewport.GetBoundingBox) | Gets the bounding box aligned with the axis XYZ that occupies this entity. | 
| `BoundingBox` | [GetModelBoundingBox](ACadSharp.Entities.Viewport.GetModelBoundingBox) | Gets the bounding box of this viewport in the model space. | 
| `List<Entity>` | [SelectEntities(System.Boolean)](ACadSharp.Entities.Viewport.SelectEntities(System.Boolean)) | Gets all the entities from the model that are in the view of the viewport. | 

