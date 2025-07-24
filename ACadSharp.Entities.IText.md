# IText Class

Common interface for all text entities in the drawing.

## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
public interface IText
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [AlignmentPoint](ACadSharp.Entities.IText.AlignmentPoint) | X-axis direction vector(in WCS). | 
| `Double` | [Height](ACadSharp.Entities.IText.Height) | Changes the height of the object. | 
| `XYZ` | [InsertPoint](ACadSharp.Entities.IText.InsertPoint) | First alignment point(in OCS). | 
| `Double` | [Rotation](ACadSharp.Entities.IText.Rotation) | Specifies the rotation angle for the object. | 
| `TextStyle` | [Style](ACadSharp.Entities.IText.Style) | Style of this text entity. | 
| `String` | [Value](ACadSharp.Entities.IText.Value) | Specifies the text string for the entity. | 

