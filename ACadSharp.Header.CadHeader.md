# CadHeader Class



## Definition

**Namespace:** [ACadSharp.Header](ACadSharp.Header)

**C#**

```C#
public class CadHeader
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [AngleBase](ACadSharp.Header.CadHeader.AngleBase) | Sets the zero (0) base angle with respect to the current UCS. | 
| `AngularDirection` | [AngularDirection](ACadSharp.Header.CadHeader.AngularDirection) | Sets the direction of positive angles. | 
| `AngularUnitFormat` | [AngularUnit](ACadSharp.Header.CadHeader.AngularUnit) | Sets units for angles. | 
| `Int16` | [AngularUnitPrecision](ACadSharp.Header.CadHeader.AngularUnitPrecision) | Sets the display precision for angular units and coordinates. | 
| `String` | [ArrowBlockName](ACadSharp.Header.CadHeader.ArrowBlockName) | Arrow block name for leaders | 
| `Boolean` | [AssociatedDimensions](ACadSharp.Header.CadHeader.AssociatedDimensions) |  | 
| `AttributeVisibilityMode` | [AttributeVisibility](ACadSharp.Header.CadHeader.AttributeVisibility) | Controls display of attributes. | 
| `Boolean` | [BlipMode](ACadSharp.Header.CadHeader.BlipMode) | System variable BLIPMODE	?? | 
| `Boolean` | [CameraDisplayObjects](ACadSharp.Header.CadHeader.CameraDisplayObjects) |  | 
| `Double` | [CameraHeight](ACadSharp.Header.CadHeader.CameraHeight) |  | 
| `Double` | [ChamferAngle](ACadSharp.Header.CadHeader.ChamferAngle) | Sets the chamfer angle when CHAMMODE is set to 1. | 
| `Double` | [ChamferDistance1](ACadSharp.Header.CadHeader.ChamferDistance1) | Sets the first chamfer distance when CHAMMODE is set to 0. | 
| `Double` | [ChamferDistance2](ACadSharp.Header.CadHeader.ChamferDistance2) | Sets the second chamfer distance when CHAMMODE is set to 0. | 
| `Double` | [ChamferLength](ACadSharp.Header.CadHeader.ChamferLength) | Sets the chamfer length when CHAMMODE is set to 1. | 
| `String` | [CodePage](ACadSharp.Header.CadHeader.CodePage) | Drawing code page. | 
| `DateTime` | [CreateDateTime](ACadSharp.Header.CadHeader.CreateDateTime) | Local date/time of drawing creation (see Special Handling of Date/Time Variables). | 
| `Boolean` | [CreateEllipseAsPolyline](ACadSharp.Header.CadHeader.CreateEllipseAsPolyline) | Controls the ellipse type created with ELLIPSE. | 
| `DimensionStyle` | [CurrentDimensionStyle](ACadSharp.Header.CadHeader.CurrentDimensionStyle) | Gets the current dimension style applied to the document or the default dimension style if no document is loaded. | 
| `String` | [CurrentDimensionStyleName](ACadSharp.Header.CadHeader.CurrentDimensionStyleName) | Dimension style name. | 
| `Color` | [CurrentEntityColor](ACadSharp.Header.CadHeader.CurrentEntityColor) | Current entity color number. | 
| `Double` | [CurrentEntityLinetypeScale](ACadSharp.Header.CadHeader.CurrentEntityLinetypeScale) | Current entity linetype scale. | 
| `LineWeightType` | [CurrentEntityLineWeight](ACadSharp.Header.CadHeader.CurrentEntityLineWeight) | Line weight of new objects | 
| `EntityPlotStyleType` | [CurrentEntityPlotStyle](ACadSharp.Header.CadHeader.CurrentEntityPlotStyle) | Plot style type of new objects | 
| `Layer` | [CurrentLayer](ACadSharp.Header.CadHeader.CurrentLayer) | Gets the current layer associated with the document. If the document is null, returns the default layer. | 
| `String` | [CurrentLayerName](ACadSharp.Header.CadHeader.CurrentLayerName) | Sets the current layer. | 
| `LineType` | [CurrentLineType](ACadSharp.Header.CadHeader.CurrentLineType) | Gets the current line type associated with the document or the default line type if no document is set. | 
| `String` | [CurrentLineTypeName](ACadSharp.Header.CadHeader.CurrentLineTypeName) | Sets the linetype of new objects. | 
| `MLineStyle` | [CurrentMLineStyle](ACadSharp.Header.CadHeader.CurrentMLineStyle) |  | 
| `String` | [CurrentMLineStyleName](ACadSharp.Header.CadHeader.CurrentMLineStyleName) | Current multiline style name. | 
| `VerticalAlignmentType` | [CurrentMultiLineJustification](ACadSharp.Header.CadHeader.CurrentMultiLineJustification) | Current multi line justification. | 
| `Double` | [CurrentMultilineScale](ACadSharp.Header.CadHeader.CurrentMultilineScale) | Current multiline scale. | 
| `TextStyle` | [CurrentTextStyle](ACadSharp.Header.CadHeader.CurrentTextStyle) | Gets the current text style applied to the document or the default text style if no document is loaded. | 
| `String` | [CurrentTextStyleName](ACadSharp.Header.CadHeader.CurrentTextStyleName) | Sets the name of the current text style. | 
| `Char` | [DgnUnderlayFramesVisibility](ACadSharp.Header.CadHeader.DgnUnderlayFramesVisibility) |  | 
| `String` | [DimensionAlternateDimensioningSuffix](ACadSharp.Header.CadHeader.DimensionAlternateDimensioningSuffix) | Alternate dimensioning suffix | 
| `Int16` | [DimensionAlternateUnitDecimalPlaces](ACadSharp.Header.CadHeader.DimensionAlternateUnitDecimalPlaces) | Alternate unit decimal places | 
| `Boolean` | [DimensionAlternateUnitDimensioning](ACadSharp.Header.CadHeader.DimensionAlternateUnitDimensioning) | Alternate unit dimensioning performed if nonzero | 
| `LinearUnitFormat` | [DimensionAlternateUnitFormat](ACadSharp.Header.CadHeader.DimensionAlternateUnitFormat) | Units format for alternate units of all dimension style family members except angular | 
| `Double` | [DimensionAlternateUnitRounding](ACadSharp.Header.CadHeader.DimensionAlternateUnitRounding) | Determines rounding of alternate units | 
| `Double` | [DimensionAlternateUnitScaleFactor](ACadSharp.Header.CadHeader.DimensionAlternateUnitScaleFactor) | Alternate unit scale factor | 
| `Int16` | [DimensionAlternateUnitToleranceDecimalPlaces](ACadSharp.Header.CadHeader.DimensionAlternateUnitToleranceDecimalPlaces) | Number of decimal places for tolerance values of an alternate units dimension | 
| `ZeroHandling` | [DimensionAlternateUnitToleranceZeroHandling](ACadSharp.Header.CadHeader.DimensionAlternateUnitToleranceZeroHandling) | Controls suppression of zeros for alternate tolerance values | 
| `ZeroHandling` | [DimensionAlternateUnitZeroHandling](ACadSharp.Header.CadHeader.DimensionAlternateUnitZeroHandling) | Controls suppression of zeros for alternate unit dimension values | 
| `Double` | [DimensionAltMzf](ACadSharp.Header.CadHeader.DimensionAltMzf) | Undocumented | 
| `String` | [DimensionAltMzs](ACadSharp.Header.CadHeader.DimensionAltMzs) | Undocumented | 
| `Int16` | [DimensionAngularDimensionDecimalPlaces](ACadSharp.Header.CadHeader.DimensionAngularDimensionDecimalPlaces) | Number of precision places displayed in angular dimensions | 
| `AngularUnitFormat` | [DimensionAngularUnit](ACadSharp.Header.CadHeader.DimensionAngularUnit) | Angle format for angular dimensions | 
| `ZeroHandling` | [DimensionAngularZeroHandling](ACadSharp.Header.CadHeader.DimensionAngularZeroHandling) | Controls suppression of zeros for angular dimensions | 
| `ArcLengthSymbolPosition` | [DimensionArcLengthSymbolPosition](ACadSharp.Header.CadHeader.DimensionArcLengthSymbolPosition) | Undocumented | 
| `Double` | [DimensionArrowSize](ACadSharp.Header.CadHeader.DimensionArrowSize) | Dimensioning arrow size | 
| `DimensionAssociation` | [DimensionAssociativity](ACadSharp.Header.CadHeader.DimensionAssociativity) | Controls the associativity of dimension objects | 
| `String` | [DimensionBlockName](ACadSharp.Header.CadHeader.DimensionBlockName) | Arrow block name | 
| `String` | [DimensionBlockNameFirst](ACadSharp.Header.CadHeader.DimensionBlockNameFirst) | First arrow block name | 
| `String` | [DimensionBlockNameSecond](ACadSharp.Header.CadHeader.DimensionBlockNameSecond) | Second arrow block name | 
| `Double` | [DimensionCenterMarkSize](ACadSharp.Header.CadHeader.DimensionCenterMarkSize) | Size of center mark/lines | 
| `Boolean` | [DimensionCursorUpdate](ACadSharp.Header.CadHeader.DimensionCursorUpdate) | Cursor functionality for user-positioned text | 
| `Int16` | [DimensionDecimalPlaces](ACadSharp.Header.CadHeader.DimensionDecimalPlaces) | Number of decimal places for the tolerance values of a primary units dimension | 
| `Char` | [DimensionDecimalSeparator](ACadSharp.Header.CadHeader.DimensionDecimalSeparator) | Single-character decimal separator used when creating dimensions whose unit format is decimal | 
| `TextArrowFitType` | [DimensionDimensionTextArrowFit](ACadSharp.Header.CadHeader.DimensionDimensionTextArrowFit) | Controls dimension text and arrow placement when space is not sufficient to place both within the extension lines | 
| `Color` | [DimensionExtensionLineColor](ACadSharp.Header.CadHeader.DimensionExtensionLineColor) | Dimension extension line color override. | 
| `Double` | [DimensionExtensionLineExtension](ACadSharp.Header.CadHeader.DimensionExtensionLineExtension) | Extension line extension override. | 
| `Double` | [DimensionExtensionLineOffset](ACadSharp.Header.CadHeader.DimensionExtensionLineOffset) | Extension line offset override. | 
| `Int16` | [DimensionFit](ACadSharp.Header.CadHeader.DimensionFit) |  | 
| `Double` | [DimensionFixedExtensionLineLength](ACadSharp.Header.CadHeader.DimensionFixedExtensionLineLength) | Undocumented | 
| `FractionFormat` | [DimensionFractionFormat](ACadSharp.Header.CadHeader.DimensionFractionFormat) | Undocumented | 
| `Boolean` | [DimensionGenerateTolerances](ACadSharp.Header.CadHeader.DimensionGenerateTolerances) | Vertical justification for tolerance values override. | 
| `Boolean` | [DimensionIsExtensionLineLengthFixed](ACadSharp.Header.CadHeader.DimensionIsExtensionLineLengthFixed) | Undocumented | 
| `Double` | [DimensionJoggedRadiusDimensionTransverseSegmentAngle](ACadSharp.Header.CadHeader.DimensionJoggedRadiusDimensionTransverseSegmentAngle) | Undocumented | 
| `Boolean` | [DimensionLimitsGeneration](ACadSharp.Header.CadHeader.DimensionLimitsGeneration) | Dimension limits generated if nonzero override. | 
| `Double` | [DimensionLinearScaleFactor](ACadSharp.Header.CadHeader.DimensionLinearScaleFactor) | Linear measurements scale factor override. | 
| `LinearUnitFormat` | [DimensionLinearUnitFormat](ACadSharp.Header.CadHeader.DimensionLinearUnitFormat) | Sets units for all dimension types except Angular | 
| `Color` | [DimensionLineColor](ACadSharp.Header.CadHeader.DimensionLineColor) | Dimension line color | 
| `Double` | [DimensionLineExtension](ACadSharp.Header.CadHeader.DimensionLineExtension) | Dimension line extension | 
| `Double` | [DimensionLineGap](ACadSharp.Header.CadHeader.DimensionLineGap) | Undocumented | 
| `Double` | [DimensionLineIncrement](ACadSharp.Header.CadHeader.DimensionLineIncrement) | Dimension line increment | 
| `String` | [DimensionLineType](ACadSharp.Header.CadHeader.DimensionLineType) | Undocumented | 
| `LineWeightType` | [DimensionLineWeight](ACadSharp.Header.CadHeader.DimensionLineWeight) | Dimension line lineweight | 
| `Double` | [DimensionMinusTolerance](ACadSharp.Header.CadHeader.DimensionMinusTolerance) | Minus tolerance | 
| `Double` | [DimensionMzf](ACadSharp.Header.CadHeader.DimensionMzf) | Undocumented | 
| `String` | [DimensionMzs](ACadSharp.Header.CadHeader.DimensionMzs) | Undocumented | 
| `Double` | [DimensionPlusTolerance](ACadSharp.Header.CadHeader.DimensionPlusTolerance) | Plus tolerance | 
| `String` | [DimensionPostFix](ACadSharp.Header.CadHeader.DimensionPostFix) | Undocumented | 
| `Double` | [DimensionRounding](ACadSharp.Header.CadHeader.DimensionRounding) | Rounding value for dimension distances | 
| `Double` | [DimensionScaleFactor](ACadSharp.Header.CadHeader.DimensionScaleFactor) | Overall dimensioning scale factor | 
| `Boolean` | [DimensionSeparateArrowBlocks](ACadSharp.Header.CadHeader.DimensionSeparateArrowBlocks) | Use separate arrow blocks if nonzero | 
| `DimensionStyle` | [DimensionstyleOverrides](ACadSharp.Header.CadHeader.DimensionstyleOverrides) | Get the <see cref="T:ACadSharp.Tables.DimensionStyle" /> override for this document. | 
| `Boolean` | [DimensionSuppressFirstDimensionLine](ACadSharp.Header.CadHeader.DimensionSuppressFirstDimensionLine) | Suppression of first extension line. | 
| `Boolean` | [DimensionSuppressFirstExtensionLine](ACadSharp.Header.CadHeader.DimensionSuppressFirstExtensionLine) | First extension line suppressed if nonzero | 
| `Boolean` | [DimensionSuppressOutsideExtensions](ACadSharp.Header.CadHeader.DimensionSuppressOutsideExtensions) | Suppress outside-extensions dimension lines if nonzero | 
| `Boolean` | [DimensionSuppressSecondDimensionLine](ACadSharp.Header.CadHeader.DimensionSuppressSecondDimensionLine) | Suppression of second extension line | 
| `Boolean` | [DimensionSuppressSecondExtensionLine](ACadSharp.Header.CadHeader.DimensionSuppressSecondExtensionLine) | Second extension line suppressed if nonzero | 
| `String` | [DimensionTex1](ACadSharp.Header.CadHeader.DimensionTex1) | Undocumented | 
| `String` | [DimensionTex2](ACadSharp.Header.CadHeader.DimensionTex2) | Undocumented | 
| `Color` | [DimensionTextBackgroundColor](ACadSharp.Header.CadHeader.DimensionTextBackgroundColor) | Undocumented | 
| `DimensionTextBackgroundFillMode` | [DimensionTextBackgroundFillMode](ACadSharp.Header.CadHeader.DimensionTextBackgroundFillMode) | Undocumented | 
| `Color` | [DimensionTextColor](ACadSharp.Header.CadHeader.DimensionTextColor) | Dimension text color | 
| `TextDirection` | [DimensionTextDirection](ACadSharp.Header.CadHeader.DimensionTextDirection) | Undocumented | 
| `Double` | [DimensionTextHeight](ACadSharp.Header.CadHeader.DimensionTextHeight) | Dimensioning text height | 
| `DimensionTextHorizontalAlignment` | [DimensionTextHorizontalAlignment](ACadSharp.Header.CadHeader.DimensionTextHorizontalAlignment) | Horizontal dimension text position | 
| `Boolean` | [DimensionTextInsideExtensions](ACadSharp.Header.CadHeader.DimensionTextInsideExtensions) | Force text inside extensions if nonzero | 
| `Boolean` | [DimensionTextInsideHorizontal](ACadSharp.Header.CadHeader.DimensionTextInsideHorizontal) | Text inside horizontal if nonzero | 
| `TextMovement` | [DimensionTextMovement](ACadSharp.Header.CadHeader.DimensionTextMovement) | Dimension text movement rules decimal | 
| `Boolean` | [DimensionTextOutsideExtensions](ACadSharp.Header.CadHeader.DimensionTextOutsideExtensions) | If text is outside the extension lines, dimension lines are forced between the extension lines if nonzero | 
| `Boolean` | [DimensionTextOutsideHorizontal](ACadSharp.Header.CadHeader.DimensionTextOutsideHorizontal) | Text outside horizontal if nonzero | 
| `TextStyle` | [DimensionTextStyle](ACadSharp.Header.CadHeader.DimensionTextStyle) | Gets the current dimension text style applied to the document or the default dimension text style if no document is loaded. | 
| `String` | [DimensionTextStyleName](ACadSharp.Header.CadHeader.DimensionTextStyleName) | Dimension text style | 
| `DimensionTextVerticalAlignment` | [DimensionTextVerticalAlignment](ACadSharp.Header.CadHeader.DimensionTextVerticalAlignment) | Text above dimension line if nonzero | 
| `Double` | [DimensionTextVerticalPosition](ACadSharp.Header.CadHeader.DimensionTextVerticalPosition) | Text vertical position | 
| `Double` | [DimensionTickSize](ACadSharp.Header.CadHeader.DimensionTickSize) | Dimensioning tick size | 
| `ToleranceAlignment` | [DimensionToleranceAlignment](ACadSharp.Header.CadHeader.DimensionToleranceAlignment) | Vertical justification for tolerance values | 
| `Int16` | [DimensionToleranceDecimalPlaces](ACadSharp.Header.CadHeader.DimensionToleranceDecimalPlaces) | Number of decimal places to display the tolerance values | 
| `Double` | [DimensionToleranceScaleFactor](ACadSharp.Header.CadHeader.DimensionToleranceScaleFactor) | Dimension tolerance display scale factor | 
| `ZeroHandling` | [DimensionToleranceZeroHandling](ACadSharp.Header.CadHeader.DimensionToleranceZeroHandling) | Controls suppression of zeros for tolerance values | 
| `Int16` | [DimensionUnit](ACadSharp.Header.CadHeader.DimensionUnit) | Controls suppression of zeros for alternate unit dimension values | 
| `ZeroHandling` | [DimensionZeroHandling](ACadSharp.Header.CadHeader.DimensionZeroHandling) | Controls suppression of zeros for primary unit values | 
| `Char` | [DisplayLightGlyphs](ACadSharp.Header.CadHeader.DisplayLightGlyphs) |  | 
| `Boolean` | [DisplayLineWeight](ACadSharp.Header.CadHeader.DisplayLineWeight) | Controls whether the lineweights of objects are displayed.<br />
0 = Lineweight is not displayed<br />
1 = Lineweight is displayed | 
| `Boolean` | [DisplaySilhouetteCurves](ACadSharp.Header.CadHeader.DisplaySilhouetteCurves) | Controls display of silhouette edges of 3D solid and surface objects in the Wireframe or 2D Wireframe visual styles. | 
| `CadDocument` | [Document](ACadSharp.Header.CadHeader.Document) | Document where this header resides | 
| `Double` | [DraftAngleFirstCrossSection](ACadSharp.Header.CadHeader.DraftAngleFirstCrossSection) |  | 
| `Double` | [DraftAngleSecondCrossSection](ACadSharp.Header.CadHeader.DraftAngleSecondCrossSection) |  | 
| `Double` | [DraftMagnitudeFirstCrossSection](ACadSharp.Header.CadHeader.DraftMagnitudeFirstCrossSection) |  | 
| `Double` | [DraftMagnitudeSecondCrossSection](ACadSharp.Header.CadHeader.DraftMagnitudeSecondCrossSection) |  | 
| `Double` | [Dw3DPrecision](ACadSharp.Header.CadHeader.Dw3DPrecision) |  | 
| `Char` | [DwgUnderlayFramesVisibility](ACadSharp.Header.CadHeader.DwgUnderlayFramesVisibility) |  | 
| `Double` | [Elevation](ACadSharp.Header.CadHeader.Elevation) | Current elevation set by ELEV command | 
| `Int16` | [EndCaps](ACadSharp.Header.CadHeader.EndCaps) | Line weight end-caps setting for new objects | 
| `ObjectSortingFlags` | [EntitySortingFlags](ACadSharp.Header.CadHeader.EntitySortingFlags) | Controls the object sorting methods | 
| `Boolean` | [ExtendedNames](ACadSharp.Header.CadHeader.ExtendedNames) | Controls symbol table naming | 
| `LineWeightType` | [ExtensionLineWeight](ACadSharp.Header.CadHeader.ExtensionLineWeight) | Extension line lineweight | 
| `XClipFrameType` | [ExternalReferenceClippingBoundaryType](ACadSharp.Header.CadHeader.ExternalReferenceClippingBoundaryType) | Determines whether xref clipping boundaries are visible or plotted in the current drawing. | 
| `Double` | [FacetResolution](ACadSharp.Header.CadHeader.FacetResolution) | Adjusts the smoothness of shaded and rendered objects, rendered shadows, and objects with hidden lines removed. | 
| `Double` | [FilletRadius](ACadSharp.Header.CadHeader.FilletRadius) | Stores the current fillet radius for 2D objects. | 
| `Boolean` | [FillMode](ACadSharp.Header.CadHeader.FillMode) | Specifies whether hatches and fills, 2D solids, and wide polylines are filled in. | 
| `String` | [FingerPrintGuid](ACadSharp.Header.CadHeader.FingerPrintGuid) | Set at creation time, uniquely identifies a particular drawing | 
| `Byte` | [HaloGapPercentage](ACadSharp.Header.CadHeader.HaloGapPercentage) | Specifies a gap to be displayed where an object is hidden by another object; the value is specified as a percent of one unit and is independent of the zoom level.A haloed line is shortened at the point where it is hidden when HIDE or the Hidden option of SHADEMODE is used | 
| `UInt64` | [HandleSeed](ACadSharp.Header.CadHeader.HandleSeed) | Next available handle. | 
| `Byte` | [HideText](ACadSharp.Header.CadHeader.HideText) | Specifies HIDETEXT system variable | 
| `String` | [HyperLinkBase](ACadSharp.Header.CadHeader.HyperLinkBase) | Path for all relative hyperlinks in the drawing. If null, the drawing path is used | 
| `IndexCreationFlags` | [IndexCreationFlags](ACadSharp.Header.CadHeader.IndexCreationFlags) | Controls whether layer and spatial indexes are created and saved in drawing files | 
| `UnitsType` | [InsUnits](ACadSharp.Header.CadHeader.InsUnits) | Default drawing units for blocks | 
| `Color` | [InterfereColor](ACadSharp.Header.CadHeader.InterfereColor) | Represents the ACI color index of the "interference objects" created during the INTERFERE command. Default value is 1 | 
| `Byte` | [IntersectionDisplay](ACadSharp.Header.CadHeader.IntersectionDisplay) |  | 
| `Int16` | [JoinStyle](ACadSharp.Header.CadHeader.JoinStyle) | Line weight joint setting for new objects | 
| `String` | [LastSavedBy](ACadSharp.Header.CadHeader.LastSavedBy) | Displays the name of the last person who modified the file | 
| `Double` | [Latitude](ACadSharp.Header.CadHeader.Latitude) | Specifies the latitude of the drawing model in decimal format. | 
| `Double` | [LensLength](ACadSharp.Header.CadHeader.LensLength) |  | 
| `Boolean` | [LimitCheckingOn](ACadSharp.Header.CadHeader.LimitCheckingOn) | Controls whether you can create objects outside the grid limits. | 
| `LinearUnitFormat` | [LinearUnitFormat](ACadSharp.Header.CadHeader.LinearUnitFormat) | Sets the linear units format for creating objects. | 
| `Int16` | [LinearUnitPrecision](ACadSharp.Header.CadHeader.LinearUnitPrecision) | Sets the display precision for linear units and coordinates. | 
| `Double` | [LineTypeScale](ACadSharp.Header.CadHeader.LineTypeScale) | Sets the global linetype scale factor. | 
| `Boolean` | [LoadOLEObject](ACadSharp.Header.CadHeader.LoadOLEObject) |  | 
| `Char` | [LoftedObjectNormals](ACadSharp.Header.CadHeader.LoftedObjectNormals) |  | 
| `Double` | [Longitude](ACadSharp.Header.CadHeader.Longitude) | Specifies the longitude of the drawing model in decimal format. | 
| `Int16` | [MaintenanceVersion](ACadSharp.Header.CadHeader.MaintenanceVersion) | Maintenance version number(should be ignored) | 
| `Int16` | [MaxViewportCount](ACadSharp.Header.CadHeader.MaxViewportCount) | Sets the maximum number of viewports that can be active at one time in a layout. | 
| `MeasurementUnits` | [MeasurementUnits](ACadSharp.Header.CadHeader.MeasurementUnits) | Controls whether the current drawing uses imperial or metric hatch pattern and linetype files. | 
| `String` | [MenuFileName](ACadSharp.Header.CadHeader.MenuFileName) | Name of menu file. | 
| `Boolean` | [MirrorText](ACadSharp.Header.CadHeader.MirrorText) | Controls how MIRROR reflects text. | 
| `XYZ` | [ModelSpaceExtMax](ACadSharp.Header.CadHeader.ModelSpaceExtMax) | X, Y, and Z drawing extents upper-right corner(in WCS) | 
| `XYZ` | [ModelSpaceExtMin](ACadSharp.Header.CadHeader.ModelSpaceExtMin) | X, Y, and Z drawing extents lower-left corner (in WCS) | 
| `XYZ` | [ModelSpaceInsertionBase](ACadSharp.Header.CadHeader.ModelSpaceInsertionBase) | Insertion base set by BASE command(in WCS) | 
| `XY` | [ModelSpaceLimitsMax](ACadSharp.Header.CadHeader.ModelSpaceLimitsMax) | XY drawing limits upper-right corner (in WCS) | 
| `XY` | [ModelSpaceLimitsMin](ACadSharp.Header.CadHeader.ModelSpaceLimitsMin) | XY drawing limits lower-left corner (in WCS) | 
| `XYZ` | [ModelSpaceOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrigin) | Origin of current UCS(in WCS) | 
| `XYZ` | [ModelSpaceOrthographicBackDOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrthographicBackDOrigin) | Point which becomes the new UCS origin after changing model space UCS to BACK when PUCSBASE is set to WORLD | 
| `XYZ` | [ModelSpaceOrthographicBottomDOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrthographicBottomDOrigin) | Point which becomes the new UCS origin after changing model space UCS to BOTTOM when PUCSBASE is set to WORLD | 
| `XYZ` | [ModelSpaceOrthographicFrontDOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrthographicFrontDOrigin) | Point which becomes the new UCS origin after changing model space UCS to FRONT when PUCSBASE is set to WORLD | 
| `XYZ` | [ModelSpaceOrthographicLeftDOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrthographicLeftDOrigin) | Point which becomes the new UCS origin after changing model space UCS to LEFT when PUCSBASE is set to WORLD | 
| `XYZ` | [ModelSpaceOrthographicRightDOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrthographicRightDOrigin) | Point which becomes the new UCS origin after changing model space UCS to RIGHT when PUCSBASE is set to WORLD | 
| `XYZ` | [ModelSpaceOrthographicTopDOrigin](ACadSharp.Header.CadHeader.ModelSpaceOrthographicTopDOrigin) | Point which becomes the new UCS origin after changing model space UCS to TOP when PUCSBASE is set to WORLD | 
| `UCS` | [ModelSpaceUcs](ACadSharp.Header.CadHeader.ModelSpaceUcs) |  | 
| `UCS` | [ModelSpaceUcsBase](ACadSharp.Header.CadHeader.ModelSpaceUcsBase) |  | 
| `XYZ` | [ModelSpaceXAxis](ACadSharp.Header.CadHeader.ModelSpaceXAxis) | Direction of the current UCS X axis (in WCS) | 
| `XYZ` | [ModelSpaceYAxis](ACadSharp.Header.CadHeader.ModelSpaceYAxis) | Direction of the current UCS Y axis (in WCS) | 
| `Double` | [NorthDirection](ACadSharp.Header.CadHeader.NorthDirection) |  | 
| `Int16` | [NumberOfSplineSegments](ACadSharp.Header.CadHeader.NumberOfSplineSegments) | Sets the number of line segments to be generated for each spline-fit polyline generated by the Spline option of the PEDIT command. | 
| `ObjectSnapMode` | [ObjectSnapMode](ACadSharp.Header.CadHeader.ObjectSnapMode) | Sets running object snaps. | 
| `Color` | [ObscuredColor](ACadSharp.Header.CadHeader.ObscuredColor) |  | 
| `Byte` | [ObscuredType](ACadSharp.Header.CadHeader.ObscuredType) |  | 
| `Boolean` | [OrthoMode](ACadSharp.Header.CadHeader.OrthoMode) | Constrains cursor movement to the perpendicular. | 
| `String` | [PaperSpaceBaseName](ACadSharp.Header.CadHeader.PaperSpaceBaseName) | Name of the UCS that defines the origin and orientation of orthographic UCS settings (paper space only) | 
| `Double` | [PaperSpaceElevation](ACadSharp.Header.CadHeader.PaperSpaceElevation) | Current elevation set by ELEV command | 
| `XYZ` | [PaperSpaceExtMax](ACadSharp.Header.CadHeader.PaperSpaceExtMax) | X, Y, and Z drawing extents upper-right corner(in WCS). | 
| `XYZ` | [PaperSpaceExtMin](ACadSharp.Header.CadHeader.PaperSpaceExtMin) | X, Y, and Z drawing extents lower-left corner (in WCS). | 
| `XYZ` | [PaperSpaceInsertionBase](ACadSharp.Header.CadHeader.PaperSpaceInsertionBase) | Paper space insertion base point. | 
| `Boolean` | [PaperSpaceLimitsChecking](ACadSharp.Header.CadHeader.PaperSpaceLimitsChecking) | Limits checking in paper space when nonzero. | 
| `XY` | [PaperSpaceLimitsMax](ACadSharp.Header.CadHeader.PaperSpaceLimitsMax) | XY drawing limits upper-right corner (in WCS). | 
| `XY` | [PaperSpaceLimitsMin](ACadSharp.Header.CadHeader.PaperSpaceLimitsMin) | XY drawing limits lower-left corner(in WCS). | 
| `SpaceLineTypeScaling` | [PaperSpaceLineTypeScaling](ACadSharp.Header.CadHeader.PaperSpaceLineTypeScaling) | Controls paper space linetype scaling. | 
| `String` | [PaperSpaceName](ACadSharp.Header.CadHeader.PaperSpaceName) | Current paper space UCS name | 
| `XYZ` | [PaperSpaceOrthographicBackDOrigin](ACadSharp.Header.CadHeader.PaperSpaceOrthographicBackDOrigin) | Point which becomes the new UCS origin after changing paper space UCS to BACK when PUCSBASE is set to WORLD | 
| `XYZ` | [PaperSpaceOrthographicBottomDOrigin](ACadSharp.Header.CadHeader.PaperSpaceOrthographicBottomDOrigin) | Point which becomes the new UCS origin after changing paper space UCS to BOTTOM when PUCSBASE is set to WORLD | 
| `XYZ` | [PaperSpaceOrthographicFrontDOrigin](ACadSharp.Header.CadHeader.PaperSpaceOrthographicFrontDOrigin) | Point which becomes the new UCS origin after changing paper space UCS to FRONT when PUCSBASE is set to WORLD | 
| `XYZ` | [PaperSpaceOrthographicLeftDOrigin](ACadSharp.Header.CadHeader.PaperSpaceOrthographicLeftDOrigin) | Point which becomes the new UCS origin after changing paper space UCS to LEFT when PUCSBASE is set to WORLD | 
| `XYZ` | [PaperSpaceOrthographicRightDOrigin](ACadSharp.Header.CadHeader.PaperSpaceOrthographicRightDOrigin) | Point which becomes the new UCS origin after changing paper space UCS to RIGHT when PUCSBASE is set to WORLD | 
| `XYZ` | [PaperSpaceOrthographicTopDOrigin](ACadSharp.Header.CadHeader.PaperSpaceOrthographicTopDOrigin) | Point which becomes the new UCS origin after changing paper space UCS to TOP when PUCSBASE is set to WORLD | 
| `UCS` | [PaperSpaceUcs](ACadSharp.Header.CadHeader.PaperSpaceUcs) |  | 
| `UCS` | [PaperSpaceUcsBase](ACadSharp.Header.CadHeader.PaperSpaceUcsBase) |  | 
| `XYZ` | [PaperSpaceUcsOrigin](ACadSharp.Header.CadHeader.PaperSpaceUcsOrigin) | Origin of current UCS (in WCS) | 
| `XYZ` | [PaperSpaceUcsXAxis](ACadSharp.Header.CadHeader.PaperSpaceUcsXAxis) | Direction of the current UCS X axis (in WCS) | 
| `XYZ` | [PaperSpaceUcsYAxis](ACadSharp.Header.CadHeader.PaperSpaceUcsYAxis) | Direction of the current UCS Y aYis (in WCS) | 
| `Int16` | [PlotStyleMode](ACadSharp.Header.CadHeader.PlotStyleMode) | Indicates whether the current drawing is in a Color-Dependent or Named Plot Style mode | 
| `Int16` | [PointDisplayMode](ACadSharp.Header.CadHeader.PointDisplayMode) | Controls how point objects are displayed. | 
| `Double` | [PointDisplaySize](ACadSharp.Header.CadHeader.PointDisplaySize) | Sets the display size for point objects. | 
| `Boolean` | [PolylineLineTypeGeneration](ACadSharp.Header.CadHeader.PolylineLineTypeGeneration) | Governs the generation of linetype patterns around the vertices of a 2D polyline:<br />
1 = Linetype is generated in a continuous pattern around vertices of the polyline<br />
0 = Each segment of the polyline starts and ends with a dash | 
| `Double` | [PolylineWidthDefault](ACadSharp.Header.CadHeader.PolylineWidthDefault) | Stores the default polyline width. | 
| `String` | [ProjectName](ACadSharp.Header.CadHeader.ProjectName) | Assigns a project name to the current drawing. Used when an external reference or image is not found on its original path. The project name points to a section in the registry that can contain one or more search paths for each project name defined. Project names and their search directories are created from the Files tab of the Options dialog box | 
| `Boolean` | [ProxyGraphics](ACadSharp.Header.CadHeader.ProxyGraphics) | Specifies whether images of proxy objects are saved in the drawing. | 
| `Boolean` | [QuickTextMode](ACadSharp.Header.CadHeader.QuickTextMode) | Quick Text mode on if nonzero | 
| `Boolean` | [RegenerationMode](ACadSharp.Header.CadHeader.RegenerationMode) | Obsolete. Controls automatic regeneration of the drawing. | 
| `Int64` | [RequiredVersions](ACadSharp.Header.CadHeader.RequiredVersions) | The default value is 0.
Read only. | 
| `Boolean` | [RetainXRefDependentVisibilitySettings](ACadSharp.Header.CadHeader.RetainXRefDependentVisibilitySettings) | Controls the properties of xref-dependent layers: <br />
0 = Don't retain xref-dependent visibility settings <br />
1 = Retain xref-dependent visibility settings <br /> | 
| `Int16` | [ShadeDiffuseToAmbientPercentage](ACadSharp.Header.CadHeader.ShadeDiffuseToAmbientPercentage) | Sets the ratio of diffuse reflective light to ambient light. | 
| `ShadeEdgeType` | [ShadeEdge](ACadSharp.Header.CadHeader.ShadeEdge) | Controls the shading of edges. | 
| `ShadowMode` | [ShadowMode](ACadSharp.Header.CadHeader.ShadowMode) | Shadow mode for a 3D object | 
| `Double` | [ShadowPlaneLocation](ACadSharp.Header.CadHeader.ShadowPlaneLocation) | Location of the ground shadow plane. This is a Z axis ordinate | 
| `Boolean` | [ShowModelSpace](ACadSharp.Header.CadHeader.ShowModelSpace) | Determines whether the Model tab or the most-recently accessed named layout tab is active. | 
| `Char` | [ShowSolidsHistory](ACadSharp.Header.CadHeader.ShowSolidsHistory) |  | 
| `Boolean` | [ShowSplineControlPoints](ACadSharp.Header.CadHeader.ShowSplineControlPoints) | Controls the display of helixes and smoothed mesh objects. | 
| `Double` | [SketchIncrement](ACadSharp.Header.CadHeader.SketchIncrement) | Sketch record increment. | 
| `Boolean` | [SketchPolylines](ACadSharp.Header.CadHeader.SketchPolylines) | Determines the object type created by the SKETCH command. | 
| `Int16` | [SolidLoftedShape](ACadSharp.Header.CadHeader.SolidLoftedShape) |  | 
| `Char` | [SolidsRetainHistory](ACadSharp.Header.CadHeader.SolidsRetainHistory) |  | 
| `Int16` | [SpatialIndexMaxTreeDepth](ACadSharp.Header.CadHeader.SpatialIndexMaxTreeDepth) | Specifies the maximum depth, that is, the number of times the tree-structured spatial index can divide into branches. | 
| `SplineType` | [SplineType](ACadSharp.Header.CadHeader.SplineType) | Sets the type of curve generated by the Spline option of the PEDIT command. | 
| `Int16` | [StackedTextAlignment](ACadSharp.Header.CadHeader.StackedTextAlignment) |  | 
| `Int16` | [StackedTextSizePercentage](ACadSharp.Header.CadHeader.StackedTextSizePercentage) |  | 
| `Double` | [StepSize](ACadSharp.Header.CadHeader.StepSize) | Specifies the size of each step when in walk or fly mode, in drawing units. | 
| `Double` | [StepsPerSecond](ACadSharp.Header.CadHeader.StepsPerSecond) | Specifies the number of steps taken per second when you are in walk or fly mode. | 
| `String` | [StyleSheetName](ACadSharp.Header.CadHeader.StyleSheetName) |  | 
| `Int16` | [SurfaceDensityU](ACadSharp.Header.CadHeader.SurfaceDensityU) | Surface density (for PEDIT Smooth) in M direction. | 
| `Int16` | [SurfaceDensityV](ACadSharp.Header.CadHeader.SurfaceDensityV) | Surface density(for PEDIT Smooth) in N direction. | 
| `Int16` | [SurfaceIsolineCount](ACadSharp.Header.CadHeader.SurfaceIsolineCount) | Specifies the number of contour lines displayed on the curved surfaces of 3D solids. | 
| `Int16` | [SurfaceMeshTabulationCount1](ACadSharp.Header.CadHeader.SurfaceMeshTabulationCount1) | Number of mesh tabulations in first direction. | 
| `Int16` | [SurfaceMeshTabulationCount2](ACadSharp.Header.CadHeader.SurfaceMeshTabulationCount2) | Number of mesh tabulations in second direction. | 
| `Int16` | [SurfaceType](ACadSharp.Header.CadHeader.SurfaceType) | Surface type for PEDIT Smooth. | 
| `Double` | [SweptSolidHeight](ACadSharp.Header.CadHeader.SweptSolidHeight) |  | 
| `Double` | [SweptSolidWidth](ACadSharp.Header.CadHeader.SweptSolidWidth) |  | 
| `Double` | [TextHeightDefault](ACadSharp.Header.CadHeader.TextHeightDefault) | Sets the default text height when creating new text objects. | 
| `Int16` | [TextQuality](ACadSharp.Header.CadHeader.TextQuality) | Sets the resolution of TrueType text for plotting and rendering. | 
| `Double` | [ThicknessDefault](ACadSharp.Header.CadHeader.ThicknessDefault) | Sets the default 3D thickness property when creating 2D geometric objects. | 
| `Int32` | [TimeZone](ACadSharp.Header.CadHeader.TimeZone) | Sets the time zone for the sun in the drawing. | 
| `TimeSpan` | [TotalEditingTime](ACadSharp.Header.CadHeader.TotalEditingTime) | Cumulative editing time for this drawing(see Special Handling of Date/Time Variables) | 
| `Double` | [TraceWidthDefault](ACadSharp.Header.CadHeader.TraceWidthDefault) | Default trace width. | 
| `String` | [UcsBaseName](ACadSharp.Header.CadHeader.UcsBaseName) | Name of the UCS that defines the origin and orientation of orthographic UCS settings | 
| `String` | [UcsName](ACadSharp.Header.CadHeader.UcsName) | Name of current UCS | 
| `Int16` | [UnitMode](ACadSharp.Header.CadHeader.UnitMode) | Controls the display format for units. | 
| `DateTime` | [UniversalCreateDateTime](ACadSharp.Header.CadHeader.UniversalCreateDateTime) | Universal date/time the drawing was created(see Special Handling of Date/Time Variables). | 
| `DateTime` | [UniversalUpdateDateTime](ACadSharp.Header.CadHeader.UniversalUpdateDateTime) | Universal date/time of the last update/save(see Special Handling of Date/Time Variables). | 
| `DateTime` | [UpdateDateTime](ACadSharp.Header.CadHeader.UpdateDateTime) | Local date/time of last drawing update(see Special Handling of Date/Time Variables). | 
| `Boolean` | [UpdateDimensionsWhileDragging](ACadSharp.Header.CadHeader.UpdateDimensionsWhileDragging) | System variable DIMSHO | 
| `Double` | [UserDouble1](ACadSharp.Header.CadHeader.UserDouble1) | Real variable intended for use by third-party developers. | 
| `Double` | [UserDouble2](ACadSharp.Header.CadHeader.UserDouble2) | Real variable intended for use by third-party developers. | 
| `Double` | [UserDouble3](ACadSharp.Header.CadHeader.UserDouble3) | Real variable intended for use by third-party developers. | 
| `Double` | [UserDouble4](ACadSharp.Header.CadHeader.UserDouble4) | Real variable intended for use by third-party developers. | 
| `Double` | [UserDouble5](ACadSharp.Header.CadHeader.UserDouble5) | Real variable intended for use by third-party developers. | 
| `TimeSpan` | [UserElapsedTimeSpan](ACadSharp.Header.CadHeader.UserElapsedTimeSpan) | User-elapsed timer | 
| `Int16` | [UserShort1](ACadSharp.Header.CadHeader.UserShort1) | Integer variable intended for use by third-party developers. | 
| `Int16` | [UserShort2](ACadSharp.Header.CadHeader.UserShort2) | Integer variable intended for use by third-party developers. | 
| `Int16` | [UserShort3](ACadSharp.Header.CadHeader.UserShort3) | Integer variable intended for use by third-party developers. | 
| `Int16` | [UserShort4](ACadSharp.Header.CadHeader.UserShort4) | Integer variable intended for use by third-party developers. | 
| `Int16` | [UserShort5](ACadSharp.Header.CadHeader.UserShort5) | Integer variable intended for use by third-party developers. | 
| `Boolean` | [UserTimer](ACadSharp.Header.CadHeader.UserTimer) | Controls the user timer for the drawing. | 
| `ACadVersion` | [Version](ACadSharp.Header.CadHeader.Version) |  | 
| `String` | [VersionGuid](ACadSharp.Header.CadHeader.VersionGuid) | Uniquely identifies a particular version of a drawing. Updated when the drawing is modified | 
| `String` | [VersionString](ACadSharp.Header.CadHeader.VersionString) | The Drawing database version number. | 
| `Double` | [ViewportDefaultViewScaleFactor](ACadSharp.Header.CadHeader.ViewportDefaultViewScaleFactor) | View scale factor for new viewports. | 
| `Boolean` | [WorldView](ACadSharp.Header.CadHeader.WorldView) | Determines whether input to the DVIEW and VPOINT commands is relative to the WCS (default) or the current UCS. | 
| `Boolean` | [XEdit](ACadSharp.Header.CadHeader.XEdit) | Controls whether the current drawing can be edited in-place when being referenced by another drawing | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Object` | [GetValue(System.String)](ACadSharp.Header.CadHeader.GetValue(System.String)) |  | 
| `Dictionary<DxfCode, Object>` | [GetValues(System.String)](ACadSharp.Header.CadHeader.GetValues(System.String)) | Get the primitive values in each dxf code | 
| `Void` | [SetValue(System.String, System.Object[])](ACadSharp.Header.CadHeader.SetValue(System.String,_System.Object[])) | Set a value of a system variable by name | 
| `String` | [ToString](ACadSharp.Header.CadHeader.ToString) |  | 

