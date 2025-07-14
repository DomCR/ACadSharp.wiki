# Color Class

Represents an ACI color that also supports true color.

## Definition

**Namespace:** [ACadSharp](ACadSharp)

**C#**

```C#
IsReadOnlyAttribute
public sealedstruct Color
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Byte` | [B](ACadSharp.Color.B) | Blue component of the color | 
| `Byte` | [G](ACadSharp.Color.G) | Green component of the color | 
| `Int16` | [Index](ACadSharp.Color.Index) | Indexed color.  If the color is stored as a true color, returns -1; | 
| `Boolean` | [IsByBlock](ACadSharp.Color.IsByBlock) | Defines if the color is defined by block. | 
| `Boolean` | [IsByLayer](ACadSharp.Color.IsByLayer) | Defines if the color is defined by layer. | 
| `Boolean` | [IsTrueColor](ACadSharp.Color.IsTrueColor) | True if the stored color is a true color.  False if the color is an indexed color. | 
| `Byte` | [R](ACadSharp.Color.R) | Red component of the color | 
| `Int32` | [TrueColor](ACadSharp.Color.TrueColor) | True color.  If the color is stored as an indexed color, returns -1; | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Boolean` | [Equals(ACadSharp.Color)](ACadSharp.Color.Equals(ACadSharp.Color)) |  | 
| `Boolean` | [Equals(System.Object)](ACadSharp.Color.Equals(System.Object)) |  | 
| `Byte` | [GetApproxIndex](ACadSharp.Color.GetApproxIndex) | Approximates color from a true color RGB. | 
| `Int32` | [GetHashCode](ACadSharp.Color.GetHashCode) |  | 
| `ReadOnlySpan<Byte>` | [GetRgb](ACadSharp.Color.GetRgb) | Returns the RGB color code | 
| `ReadOnlySpan<Byte>` | [GetTrueColorRgb](ACadSharp.Color.GetTrueColorRgb) | Returns the RGB color code using the true color value. | 
| `String` | [ToString](ACadSharp.Color.ToString) |  | 

