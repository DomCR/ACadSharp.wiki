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
| `Double` | [LineWeightRatio](ACadSharp.IO.SvgConfiguration.LineWeightRatio) | The <see cref="P:ACadSharp.Entities.Entity.LineWeight" /> will be divided by this value to process the stroke-width in the svg. | 
| `Double` | [PointRadius](ACadSharp.IO.SvgConfiguration.PointRadius) | Radius applied for the points. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [GetLineWeightValue(ACadSharp.LineweightType)](ACadSharp.IO.SvgConfiguration.GetLineWeightValue(ACadSharp.LineweightType)) | Get the value of the stroke-width. | 

