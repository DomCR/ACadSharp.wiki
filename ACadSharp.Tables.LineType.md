# LineType Class

Represents a <see cref="T:ACadSharp.Tables.LineType" /> entry.

## Remarks

Object name <see cref="F:ACadSharp.DxfFileToken.TableLinetype" /> <br />
Dxf class name <see cref="F:ACadSharp.DxfSubclassMarker.Linetype" />

## Definition

**Namespace:** [ACadSharp.Tables](ACadSharp.Tables)

**C#**

```C#
DxfNameAttribute
DxfSubClassAttribute
public class LineType
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Char` | [Alignment](ACadSharp.Tables.LineType.Alignment) | Alignment code. | 
| `String` | [Description](ACadSharp.Tables.LineType.Description) | Descriptive text for line type. | 
| `String` | [ObjectName](ACadSharp.Tables.LineType.ObjectName) |  | 
| `ObjectType` | [ObjectType](ACadSharp.Tables.LineType.ObjectType) |  | 
| `Double` | [PatternLen](ACadSharp.Tables.LineType.PatternLen) | Total pattern length. | 
| `IEnumerable<Segment>` | [Segments](ACadSharp.Tables.LineType.Segments) | LineType Segments | 
| `String` | [SubclassMarker](ACadSharp.Tables.LineType.SubclassMarker) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [AddSegment(ACadSharp.Tables.LineType.Segment)](ACadSharp.Tables.LineType.AddSegment(ACadSharp.Tables.LineType.Segment)) | Add a segment to this line type. | 
| `CadObject` | [Clone](ACadSharp.Tables.LineType.Clone) |  | 

