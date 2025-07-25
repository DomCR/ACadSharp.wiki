# SvgConfiguration Class

Configuration for writing SVG files.

## Definition

**Namespace:** [ACadSharp.IO](ACadSharp.IO)

**C#**

```C#
public class SvgConfiguration
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [DefaultLineWeight](ACadSharp.IO.SvgConfiguration.DefaultLineWeight) | Weight value for the <see cref="F:ACadSharp.LineweightType.Default" />.  | 
| `Double` | [LineWeightRatio](ACadSharp.IO.SvgConfiguration.LineWeightRatio) | The <see cref="T:ACadSharp.LineweightType" /> will be divided by this value to process the stroke-width in the svg when the units are <see cref="F:ACadSharp.Types.Units.UnitsType.Unitless" />. | 
| `Double` | [PointRadius](ACadSharp.IO.SvgConfiguration.PointRadius) | Radius applied for the points. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [GetLineWeightValue(ACadSharp.LineweightType, ACadSharp.Types.Units.UnitsType)](ACadSharp.IO.SvgConfiguration.GetLineWeightValue(ACadSharp.LineweightType,_ACadSharp.Types.Units.UnitsType)) | Get the value of the stroke-width in mm. | 

