# DwgPreview Class

Stores the thumbnail information to generate the preview for a CadDocument.

## Definition

**Namespace:** [ACadSharp](ACadSharp)

**C#**

```C#
public class DwgPreview
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `PreviewType` | [Code](ACadSharp.DwgPreview.Code) | Code that specifies the type of media stored in the preview. | 
| `Byte[]` | [RawHeader](ACadSharp.DwgPreview.RawHeader) | Header for the preview section. | 
| `Byte[]` | [RawImage](ACadSharp.DwgPreview.RawImage) | Bytes conforming the thumbnail. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [Save(System.String)](ACadSharp.DwgPreview.Save(System.String)) | Save the image into a file. | 

