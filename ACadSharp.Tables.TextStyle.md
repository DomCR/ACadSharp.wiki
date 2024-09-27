# TextStyle Class

Represents a <see cref="T:ACadSharp.Tables.TextStyle" /> entry.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableStyle" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.TextStyle" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class TextStyle
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [BigFontFilename](ACadSharp.Tables.TextStyle.BigFontFilename) | Big-font file name, blank if none. | 
| `String` | [Filename](ACadSharp.Tables.TextStyle.Filename) | Primary font file name. | 
| `StyleFlags` | [Flags](ACadSharp.Tables.TextStyle.Flags) | Style state flags. | 
| `Double` | [Height](ACadSharp.Tables.TextStyle.Height) | Fixed text height; 0 if not fixed | 
| `Boolean` | [IsShapeFile](ACadSharp.Tables.TextStyle.IsShapeFile) | Flag that indicates weather this <see cref="T:ACadSharp.Tables.TextStyle" /> is linked to a Shape file | 
| `Double` | [LastHeight](ACadSharp.Tables.TextStyle.LastHeight) | Last height used | 
| `TextMirrorFlag` | [MirrorFlag](ACadSharp.Tables.TextStyle.MirrorFlag) | Mirror flags. | 
| `String` | [Name](ACadSharp.Tables.TextStyle.Name) | Name identifier for this object. | 
| `String` | [ObjectName](ACadSharp.Tables.TextStyle.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.TextStyle.ObjectType) |  | 
| `Double` | [ObliqueAngle](ACadSharp.Tables.TextStyle.ObliqueAngle) | Specifies the oblique angle of the object. | 
| `String` | [SubclassMarker](ACadSharp.Tables.TextStyle.SubclassMarker) |  | 
| `FontFlags` | [TrueType](ACadSharp.Tables.TextStyle.TrueType) | A long value which contains a true-type font’s pitch and family, character set, and italic and bold flags | 
| `Double` | [Width](ACadSharp.Tables.TextStyle.Width) | Width factor | 

