# DimensionStyle Class

Represents a <see cref="T:ACadSharp.Tables.DimensionStyle" /> table entry.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableDimstyle" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.DimensionStyle" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class DimensionStyle
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [AlternateDimensioningSuffix](ACadSharp.Tables.DimensionStyle.AlternateDimensioningSuffix) | Specifies a text prefix or suffix (or both) to the alternate dimension
measurement for all types of dimensions except angular
(see DIMAPOST System Variable). | 
| `Int16` | [AlternateUnitDecimalPlaces](ACadSharp.Tables.DimensionStyle.AlternateUnitDecimalPlaces) | Controls the number of decimal places in alternate units
(see DIMALTD System Variable). | 
| `Boolean` | [AlternateUnitDimensioning](ACadSharp.Tables.DimensionStyle.AlternateUnitDimensioning) | Controls the display of alternate units in dimensions
(see DIMALT System Variable). | 
| `LinearUnitFormat` | [AlternateUnitFormat](ACadSharp.Tables.DimensionStyle.AlternateUnitFormat) | Gets or sets the units format for alternate units of all dimension sub-styles
except Angular
(see DIMALTU System Variable). | 
| `Double` | [AlternateUnitRounding](ACadSharp.Tables.DimensionStyle.AlternateUnitRounding) | Rounds off the alternate dimension units
(see DIMALTRND System Variable). | 
| `Double` | [AlternateUnitScaleFactor](ACadSharp.Tables.DimensionStyle.AlternateUnitScaleFactor) | Controls the multiplier for alternate units
(see DIMALTF System Variable). | 
| `Int16` | [AlternateUnitToleranceDecimalPlaces](ACadSharp.Tables.DimensionStyle.AlternateUnitToleranceDecimalPlaces) | Gets or sets the number of decimal places for the tolerance values in the alternate
units of a dimension
(see DIMALTTD System Variable). | 
| `ZeroHandling` | [AlternateUnitToleranceZeroHandling](ACadSharp.Tables.DimensionStyle.AlternateUnitToleranceZeroHandling) | Controls suppression of zeros in tolerance values
(see DIMALTTZ System Variable). | 
| `ZeroHandling` | [AlternateUnitZeroHandling](ACadSharp.Tables.DimensionStyle.AlternateUnitZeroHandling) | Controls the suppression of zeros for alternate unit dimension values
(see DIMALTZ System Variable). | 
| `Int16` | [AngularDecimalPlaces](ACadSharp.Tables.DimensionStyle.AngularDecimalPlaces) | Controls the number of precision places displayed in angular dimensions
(see DIMADEC System Variable). | 
| `AngularUnitFormat` | [AngularUnit](ACadSharp.Tables.DimensionStyle.AngularUnit) | Gets or sets the units format for angular dimensions
(see DIMAUNIT System Variable). | 
| `ZeroHandling` | [AngularZeroHandling](ACadSharp.Tables.DimensionStyle.AngularZeroHandling) | Suppresses zeros for angular dimensions
(see DIMAZIN System Variable). | 
| `ArcLengthSymbolPosition` | [ArcLengthSymbolPosition](ACadSharp.Tables.DimensionStyle.ArcLengthSymbolPosition) | Controls display of the arc symbol in an arc length dimension
(see DIMARCSYM System Variable). | 
| `BlockRecord` | [ArrowBlock](ACadSharp.Tables.DimensionStyle.ArrowBlock) | Gets or sets the arrowhead block displayed at the ends of dimension lines
(see DIMBLK System Variable). | 
| `Double` | [ArrowSize](ACadSharp.Tables.DimensionStyle.ArrowSize) | Controls the size of dimension line and leader line arrowheads. Also controls the
size of hook lines
(see DIMASZ System Variable). | 
| `Double` | [CenterMarkSize](ACadSharp.Tables.DimensionStyle.CenterMarkSize) | Controls drawing of circle or arc center marks and centerlines by the
DIMCENTER, DIMDIAMETER, and DIMRADIUS commands
(see DIMCEN System Variable). | 
| `Boolean` | [CursorUpdate](ACadSharp.Tables.DimensionStyle.CursorUpdate) | Controls options for user-positioned text
(see DIMUPT System Variable). | 
| `Int16` | [DecimalPlaces](ACadSharp.Tables.DimensionStyle.DecimalPlaces) | Gets or sets the number of decimal places displayed for the primary
units of a dimension
(see DIMDEC System Variable). | 
| `Char` | [DecimalSeparator](ACadSharp.Tables.DimensionStyle.DecimalSeparator) | Specifies a single-character decimal separator to use when creating dimensions whose unit
format is decimal
(see DIMDSEP System Variable). | 
| `BlockRecord` | [DimArrow1](ACadSharp.Tables.DimensionStyle.DimArrow1) | Gets or sets the arrowhead for the first end of the dimension line when
<see cref="P:ACadSharp.Tables.DimensionStyle.SeparateArrowBlocks" /> is on (true)
(see DIMBLK1 System Variable). | 
| `BlockRecord` | [DimArrow2](ACadSharp.Tables.DimensionStyle.DimArrow2) | Gets or sets the arrowhead for the first end of the dimension line when
<see cref="P:ACadSharp.Tables.DimensionStyle.SeparateArrowBlocks" /> is on (true)
(see DIMBLK2 System Variable). | 
| `Int16` | [DimensionFit](ACadSharp.Tables.DimensionStyle.DimensionFit) | Determines how dimension text and arrows are arranged when space is not sufficient to
place both within the extension lines.
(see DIMFIT System Variable). | 
| `Color` | [DimensionLineColor](ACadSharp.Tables.DimensionStyle.DimensionLineColor) | Gets or sets colors to dimension lines, arrowheads, and dimension leader lines
(see DIMCLRD System Variable). | 
| `Double` | [DimensionLineExtension](ACadSharp.Tables.DimensionStyle.DimensionLineExtension) | Sets the distance the dimension line extends beyond the extension line when
oblique strokes are drawn instead of arrowheads.
(see DIMDLE System Variable). | 
| `Double` | [DimensionLineGap](ACadSharp.Tables.DimensionStyle.DimensionLineGap) | Gets or sets the distance around the dimension text when the dimension line breaks to
accommodate dimension text
(see DIMGAP System Variable). | 
| `Double` | [DimensionLineIncrement](ACadSharp.Tables.DimensionStyle.DimensionLineIncrement) | Controls the spacing of the dimension lines in baseline dimensions
(see DIMDLI System Variable). | 
| `LineweightType` | [DimensionLineWeight](ACadSharp.Tables.DimensionStyle.DimensionLineWeight) | Assigns line weight to dimension lines
(see DIMLWD System Variable). | 
| `TextArrowFitType` | [DimensionTextArrowFit](ACadSharp.Tables.DimensionStyle.DimensionTextArrowFit) | Determines how dimension text and arrows are arranged when space is not sufficient
to place both within the extension lines.
(see DIMATFIT System Variable). | 
| `Int16` | [DimensionUnit](ACadSharp.Tables.DimensionStyle.DimensionUnit) | DIMUNIT (obsolete, now use DIMLUNIT AND DIMFRAC) | 
| `Color` | [ExtensionLineColor](ACadSharp.Tables.DimensionStyle.ExtensionLineColor) | Gets or sets colors to extension lines, center marks, and centerlines
(see DIMCLRE System Variable). | 
| `Double` | [ExtensionLineExtension](ACadSharp.Tables.DimensionStyle.ExtensionLineExtension) | Specifies how far to extend the extension line beyond the dimension line
(see DIMEXE System Variable). | 
| `Double` | [ExtensionLineOffset](ACadSharp.Tables.DimensionStyle.ExtensionLineOffset) | Specifies how far extension lines are offset from origin points
(see DIMEXO System Variable). | 
| `LineweightType` | [ExtensionLineWeight](ACadSharp.Tables.DimensionStyle.ExtensionLineWeight) | Assigns line weight to extension lines
(see DIMLWE System Variable). | 
| `Double` | [FixedExtensionLineLength](ACadSharp.Tables.DimensionStyle.FixedExtensionLineLength) | Sets the total length of the extension lines starting from the dimension line
toward the dimension origin
(see DIMFXL System Variable). | 
| `FractionFormat` | [FractionFormat](ACadSharp.Tables.DimensionStyle.FractionFormat) | Gets or sets the fraction format when <see cref="P:ACadSharp.Tables.DimensionStyle.LinearUnitFormat" /> is set to 4 (Architectural) or 5 (Fractional).
(see DIMFRAC System Variable). | 
| `Boolean` | [GenerateTolerances](ACadSharp.Tables.DimensionStyle.GenerateTolerances) | Appends tolerances to dimension text
(see DIMTOL System Variable). | 
| `Boolean` | [IsExtensionLineLengthFixed](ACadSharp.Tables.DimensionStyle.IsExtensionLineLengthFixed) | Controls whether extension lines are set to a fixed length
(see DIMFXLON System Variable). | 
| `Double` | [JoggedRadiusDimensionTransverseSegmentAngle](ACadSharp.Tables.DimensionStyle.JoggedRadiusDimensionTransverseSegmentAngle) | Determines the angle of the transverse segment of the dimension line in a jogged radius dimension in radians.
(see DIMJOGANG System Variable). | 
| `BlockRecord` | [LeaderArrow](ACadSharp.Tables.DimensionStyle.LeaderArrow) | Specifies the arrow type for leaders
(see DIMLDRBLK System Variable). | 
| `Boolean` | [LimitsGeneration](ACadSharp.Tables.DimensionStyle.LimitsGeneration) | Generates dimension limits as the default text
(see DIMLIM System Variable). | 
| `Double` | [LinearScaleFactor](ACadSharp.Tables.DimensionStyle.LinearScaleFactor) | Sets a scale factor for linear dimension measurements
(see DIMLFAC System Variable). | 
| `LinearUnitFormat` | [LinearUnitFormat](ACadSharp.Tables.DimensionStyle.LinearUnitFormat) | Gets or sets units for all dimension types except Angular
(see DIMLUNIT System Variable). | 
| `LineType` | [LineType](ACadSharp.Tables.DimensionStyle.LineType) | Line type for the main line of the dimension. | 
| `LineType` | [LineTypeExt1](ACadSharp.Tables.DimensionStyle.LineTypeExt1) | Line type for the extension line 1. | 
| `LineType` | [LineTypeExt2](ACadSharp.Tables.DimensionStyle.LineTypeExt2) | Line type for the extension line 2. | 
| `Double` | [MinusTolerance](ACadSharp.Tables.DimensionStyle.MinusTolerance) | Gets or sets the minimum (or lower) tolerance limit for dimension text when
<see cref="P:ACadSharp.Tables.DimensionStyle.GenerateTolerances" /> or <see cref="P:ACadSharp.Tables.DimensionStyle.LimitsGeneration" /> is on (true).
(see DIMTM System Variable). | 
| `String` | [ObjectName](ACadSharp.Tables.DimensionStyle.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.DimensionStyle.ObjectType) |  | 
| `Double` | [PlusTolerance](ACadSharp.Tables.DimensionStyle.PlusTolerance) | Gets or sets the maximum (or upper) tolerance limit for dimension text when
<see cref="P:ACadSharp.Tables.DimensionStyle.GenerateTolerances" /> or <see cref="P:ACadSharp.Tables.DimensionStyle.LimitsGeneration" /> is on (true)
(see DIMTP System Variable). | 
| `String` | [PostFix](ACadSharp.Tables.DimensionStyle.PostFix) | Specifies a text prefix or suffix (or both) to the dimension measurement
(see DIMPOST System Variable). | 
| `String` | [Prefix](ACadSharp.Tables.DimensionStyle.Prefix) | Gets or sets the prefix based on the <see cref="P:ACadSharp.Tables.DimensionStyle.PostFix" /> value. | 
| `Double` | [Rounding](ACadSharp.Tables.DimensionStyle.Rounding) | Rounds all dimensioning distances to the specified value
(see DIMRND System Variable). | 
| `Double` | [ScaleFactor](ACadSharp.Tables.DimensionStyle.ScaleFactor) | Gets or sets the overall scale factor applied to dimensioning variables that specify
sizes, distances, or offsets
(see DIMSCALE System Variable). | 
| `Boolean` | [SeparateArrowBlocks](ACadSharp.Tables.DimensionStyle.SeparateArrowBlocks) | Controls the display of dimension line arrowhead blocks
(see DIMSAH System Variable). | 
| `TextStyle` | [Style](ACadSharp.Tables.DimensionStyle.Style) | Specifies the text style of the dimension
(see DIMTXSTY System Variable). | 
| `String` | [SubclassMarker](ACadSharp.Tables.DimensionStyle.SubclassMarker) |  | 
| `String` | [Suffix](ACadSharp.Tables.DimensionStyle.Suffix) | Gets or sets the suffix based on the <see cref="P:ACadSharp.Tables.DimensionStyle.PostFix" /> value. | 
| `Boolean` | [SuppressFirstDimensionLine](ACadSharp.Tables.DimensionStyle.SuppressFirstDimensionLine) | Controls suppression of the first dimension line and arrowhead
(see DIMSD1 System Variable). | 
| `Boolean` | [SuppressFirstExtensionLine](ACadSharp.Tables.DimensionStyle.SuppressFirstExtensionLine) | Suppresses display of the first extension line
(see DIMSE1 System Variable). | 
| `Boolean` | [SuppressOutsideExtensions](ACadSharp.Tables.DimensionStyle.SuppressOutsideExtensions) | Suppresses arrowheads if not enough space is available inside the extension lines
(see DIMSOXD System Variable). | 
| `Boolean` | [SuppressSecondDimensionLine](ACadSharp.Tables.DimensionStyle.SuppressSecondDimensionLine) | Controls suppression of the second dimension line and arrowhead
(see DIMSD2 System Variable). | 
| `Boolean` | [SuppressSecondExtensionLine](ACadSharp.Tables.DimensionStyle.SuppressSecondExtensionLine) | Suppresses display of the second extension line
(see DIMSE2 System Variable). | 
| `Color` | [TextBackgroundColor](ACadSharp.Tables.DimensionStyle.TextBackgroundColor) | Sets the color for the text background in dimensions.
(see DIMTFILLCLR System Variable). | 
| `DimensionTextBackgroundFillMode` | [TextBackgroundFillMode](ACadSharp.Tables.DimensionStyle.TextBackgroundFillMode) | Controls the background of dimension text
(see DIMTFILL System Variable). | 
| `Color` | [TextColor](ACadSharp.Tables.DimensionStyle.TextColor) | Assigns colors to dimension text
(see DIMCLRT System Variable). | 
| `TextDirection` | [TextDirection](ACadSharp.Tables.DimensionStyle.TextDirection) | Specifies the reading direction of the dimension text
(see DIMTXTDIRECTION System Variable). | 
| `Double` | [TextHeight](ACadSharp.Tables.DimensionStyle.TextHeight) | Specifies the height of dimension text, unless the current text style has a fixed height
(see DIMTXT System Variable). | 
| `DimensionTextHorizontalAlignment` | [TextHorizontalAlignment](ACadSharp.Tables.DimensionStyle.TextHorizontalAlignment) | Controls the horizontal positioning of dimension text
(see DIMJUST System Variable). | 
| `Boolean` | [TextInsideExtensions](ACadSharp.Tables.DimensionStyle.TextInsideExtensions) | Draws text between extension lines
(see DIMTIX System Variable). | 
| `Boolean` | [TextInsideHorizontal](ACadSharp.Tables.DimensionStyle.TextInsideHorizontal) | Controls the position of dimension text inside the extension lines for all
dimension types except Ordinate.
(see DIMTIH System Variable). | 
| `TextMovement` | [TextMovement](ACadSharp.Tables.DimensionStyle.TextMovement) | Sets dimension text movement rules
(see DIMTMOVE System Variable). | 
| `Boolean` | [TextOutsideExtensions](ACadSharp.Tables.DimensionStyle.TextOutsideExtensions) | Controls whether a dimension line is drawn between the extension lines even when the text
is placed outside.
(see DIMTOFL System Variable). | 
| `Boolean` | [TextOutsideHorizontal](ACadSharp.Tables.DimensionStyle.TextOutsideHorizontal) | Controls the position of dimension text outside the extension lines
(see DIMTOH System Variable). | 
| `DimensionTextVerticalAlignment` | [TextVerticalAlignment](ACadSharp.Tables.DimensionStyle.TextVerticalAlignment) | Controls the vertical position of text in relation to the dimension line
(see DIMTAD System Variable). | 
| `Double` | [TextVerticalPosition](ACadSharp.Tables.DimensionStyle.TextVerticalPosition) | Controls the vertical position of dimension text above or below the dimension line
(see DIMTVP System Variable). | 
| `Double` | [TickSize](ACadSharp.Tables.DimensionStyle.TickSize) | Specifies the size of oblique strokes drawn instead of arrowheads for linear, radius,
and diameter dimensioning
(see DIMTSZ System Variable). | 
| `ToleranceAlignment` | [ToleranceAlignment](ACadSharp.Tables.DimensionStyle.ToleranceAlignment) | Gets or sets the vertical justification for tolerance values relative to the nominal dimension text.
(see DIMTOLJ System Variable). | 
| `Int16` | [ToleranceDecimalPlaces](ACadSharp.Tables.DimensionStyle.ToleranceDecimalPlaces) | Gets or sets the number of decimal places to display in tolerance values
for the primary units in a dimension
(see DIMTDEC System Variable). | 
| `Double` | [ToleranceScaleFactor](ACadSharp.Tables.DimensionStyle.ToleranceScaleFactor) | Specifies a scale factor for the text height of fractions and tolerance values relative
to the dimension text height, as set by <see cref="P:ACadSharp.Tables.DimensionStyle.TextHeight" />
(see DIMTFAC System Variable). | 
| `ZeroHandling` | [ToleranceZeroHandling](ACadSharp.Tables.DimensionStyle.ToleranceZeroHandling) | Controls the suppression of zeros in tolerance values
(see DIMTZIN System Variable). | 
| `ZeroHandling` | [ZeroHandling](ACadSharp.Tables.DimensionStyle.ZeroHandling) | Controls the suppression of zeros in the primary unit value
(see DIMZIN System Variable). | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [ApplyRounding(System.Double, System.Boolean)](ACadSharp.Tables.DimensionStyle.ApplyRounding(System.Double,_System.Boolean)) | Apply the rounding of the style to the value. | 
| `CadObject` | [Clone](ACadSharp.Tables.DimensionStyle.Clone) |  | 
| `UnitStyleFormat` | [GetAlternateUnitStyleFormat](ACadSharp.Tables.DimensionStyle.GetAlternateUnitStyleFormat) | Get the alternate unit style format for this dimension style. | 
| `UnitStyleFormat` | [GetUnitStyleFormat](ACadSharp.Tables.DimensionStyle.GetUnitStyleFormat) | Get the unit style format for this dimension style. | 

