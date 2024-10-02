# Layer Class

Represents a <see cref="T:ACadSharp.Tables.Layer" /> entry

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableLayer" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Layer" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class Layer
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Color` | [Color](ACadSharp.Tables.Layer.Color) | Color | 
| `LayerFlags` | [Flags](ACadSharp.Tables.Layer.Flags) | Layer state flags. | 
| `Boolean` | [IsOn](ACadSharp.Tables.Layer.IsOn) | Indicates if the Layer is visible in the model | 
| `LineType` | [LineType](ACadSharp.Tables.Layer.LineType) | The line type of an object. The default line type is the line type of the layer (ByLayer). | 
| `LineweightType` | [LineWeight](ACadSharp.Tables.Layer.LineWeight) | Specifies the line weight of an individual object or the default line weight for the drawing. | 
| `Material` | [Material](ACadSharp.Tables.Layer.Material) | Hard-pointer ID/handle to Material object | 
| `String` | [ObjectName](ACadSharp.Tables.Layer.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.Layer.ObjectType) |  | 
| `Boolean` | [PlotFlag](ACadSharp.Tables.Layer.PlotFlag) | Specifies if the layer is plottable. | 
| `UInt64` | [PlotStyleName](ACadSharp.Tables.Layer.PlotStyleName) | PlotStyleName object | 
| `String` | [SubclassMarker](ACadSharp.Tables.Layer.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `CadObject` | [Clone](ACadSharp.Tables.Layer.Clone) |  | 

