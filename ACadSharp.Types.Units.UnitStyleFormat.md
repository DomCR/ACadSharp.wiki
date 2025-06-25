# UnitStyleFormat Class

Represents the parameters to convert linear and angular units to its string representation.

## Definition

**Namespace:** [ACadSharp.Types.Units](ACadSharp.Types.Units)

**C#**

```C#
public class UnitStyleFormat
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Int16` | [AngularDecimalPlaces](ACadSharp.Types.Units.UnitStyleFormat.AngularDecimalPlaces) | Gets or sets the number of decimal places for angular units. | 
| `ZeroHandling` | [AngularZeroHandling](ACadSharp.Types.Units.UnitStyleFormat.AngularZeroHandling) | Gets or sets the suppression of zeros in the angular values. | 
| `String` | [DecimalSeparator](ACadSharp.Types.Units.UnitStyleFormat.DecimalSeparator) | Gets or set the decimal separator. | 
| `String` | [DegreesSymbol](ACadSharp.Types.Units.UnitStyleFormat.DegreesSymbol) | Gets or set the angle degrees symbol. | 
| `String` | [FeetInchesSeparator](ACadSharp.Types.Units.UnitStyleFormat.FeetInchesSeparator) | Gets or sets the separator between feet and inches. | 
| `String` | [FeetSymbol](ACadSharp.Types.Units.UnitStyleFormat.FeetSymbol) | Gets or set the feet symbol. | 
| `Double` | [FractionHeightScale](ACadSharp.Types.Units.UnitStyleFormat.FractionHeightScale) | Gets or sets the scale of fractions relative to dimension text height. | 
| `FractionFormat` | [FractionType](ACadSharp.Types.Units.UnitStyleFormat.FractionType) | Gets or sets the fraction format for architectural or fractional units. | 
| `String` | [GradiansSymbol](ACadSharp.Types.Units.UnitStyleFormat.GradiansSymbol) | Gets or set the angle gradians symbol. | 
| `String` | [InchesSymbol](ACadSharp.Types.Units.UnitStyleFormat.InchesSymbol) | Gets or set the inches symbol. | 
| `Int16` | [LinearDecimalPlaces](ACadSharp.Types.Units.UnitStyleFormat.LinearDecimalPlaces) | Gets or sets the number of decimal places for linear units. | 
| `ZeroHandling` | [LinearZeroHandling](ACadSharp.Types.Units.UnitStyleFormat.LinearZeroHandling) | Gets or sets the suppression of zeros in the linear values. | 
| `String` | [MinutesSymbol](ACadSharp.Types.Units.UnitStyleFormat.MinutesSymbol) | Gets or set the angle minutes symbol. | 
| `String` | [RadiansSymbol](ACadSharp.Types.Units.UnitStyleFormat.RadiansSymbol) | Gets or set the angle radians symbol. | 
| `String` | [SecondsSymbol](ACadSharp.Types.Units.UnitStyleFormat.SecondsSymbol) | Gets or set the angle seconds symbol. | 
| `Boolean` | [SuppressAngularLeadingZeros](ACadSharp.Types.Units.UnitStyleFormat.SuppressAngularLeadingZeros) | Suppresses leading zeros in angular decimal dimensions (for example, 0.5000 becomes .5000). | 
| `Boolean` | [SuppressAngularTrailingZeros](ACadSharp.Types.Units.UnitStyleFormat.SuppressAngularTrailingZeros) | Suppresses trailing zeros in angular decimal dimensions (for example, 12.5000 becomes 12.5). | 
| `Boolean` | [SuppressLinearLeadingZeros](ACadSharp.Types.Units.UnitStyleFormat.SuppressLinearLeadingZeros) | Suppresses leading zeros in linear decimal dimensions (for example, 0.5000 becomes .5000). | 
| `Boolean` | [SuppressLinearTrailingZeros](ACadSharp.Types.Units.UnitStyleFormat.SuppressLinearTrailingZeros) | Suppresses trailing zeros in linear decimal dimensions (for example, 12.5000 becomes 12.5). | 
| `Boolean` | [SuppressZeroFeet](ACadSharp.Types.Units.UnitStyleFormat.SuppressZeroFeet) | Suppresses zero feet in architectural dimensions. | 
| `Boolean` | [SuppressZeroInches](ACadSharp.Types.Units.UnitStyleFormat.SuppressZeroInches) | Suppresses zero inches in architectural dimensions. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [GetZeroHandlingFormat(System.Boolean)](ACadSharp.Types.Units.UnitStyleFormat.GetZeroHandlingFormat(System.Boolean)) | Get the string format based on the zero handling of the style. | 
| `String` | [ToArchitectural(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToArchitectural(System.Double)) | Converts a value into its feet and fractional inches string representation. | 
| `String` | [ToDecimal(System.Double, System.Boolean)](ACadSharp.Types.Units.UnitStyleFormat.ToDecimal(System.Double,_System.Boolean)) | Converts a value into its decimal string representation. | 
| `String` | [ToDegreesMinutesSeconds(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToDegreesMinutesSeconds(System.Double)) | Converts an angle value in degrees into its degrees, minutes and seconds string representation. | 
| `String` | [ToEngineering(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToEngineering(System.Double)) | Converts a value into its feet and decimal inches string representation. | 
| `String` | [ToFractional(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToFractional(System.Double)) | Converts a value into its fractional string representation. | 
| `String` | [ToGradians(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToGradians(System.Double)) | Converts an angle value in radians into its gradians string representation. | 
| `String` | [ToRadians(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToRadians(System.Double)) | Converts an angle value in radians into its string representation. | 
| `String` | [ToScientific(System.Double)](ACadSharp.Types.Units.UnitStyleFormat.ToScientific(System.Double)) | Converts a value into its scientific string representation. | 

