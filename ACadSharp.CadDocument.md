# CadDocument Class

A CAD drawing.

## Definition

**Namespace:** [ACadSharp](ACadSharp)

**C#**

```C#
public class CadDocument
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `AppIdsTable` | [AppIds](ACadSharp.CadDocument.AppIds) | The collection of all registered applications in the drawing. | 
| `BlockRecordsTable` | [BlockRecords](ACadSharp.CadDocument.BlockRecords) | The collection of all block records in the drawing. | 
| `DxfClassCollection` | [Classes](ACadSharp.CadDocument.Classes) | Dxf classes defined in this document. | 
| `ColorCollection` | [Colors](ACadSharp.CadDocument.Colors) | The collection of all book colors in the drawing. | 
| `DictionaryVariableCollection` | [DictionaryVariables](ACadSharp.CadDocument.DictionaryVariables) | The collection of the system variables in the drawing. | 
| `DimensionStylesTable` | [DimensionStyles](ACadSharp.CadDocument.DimensionStyles) | The collection of all dimension styles in the drawing. | 
| `CadObjectCollection<Entity>` | [Entities](ACadSharp.CadDocument.Entities) | Collection with all the entities in the drawing | 
| `GroupCollection` | [Groups](ACadSharp.CadDocument.Groups) | The collection of all groups in the drawing. | 
| `UInt64` | [Handle](ACadSharp.CadDocument.Handle) | The document handle is always 0, this field makes sure that no object overrides this value. | 
| `CadHeader` | [Header](ACadSharp.CadDocument.Header) | Contains all the header variables for this document. | 
| `ImageDefinitionCollection` | [ImageDefinitions](ACadSharp.CadDocument.ImageDefinitions) | The collection of all images in the drawing. | 
| `LayersTable` | [Layers](ACadSharp.CadDocument.Layers) | The collection of all layers in the drawing. | 
| `LayoutCollection` | [Layouts](ACadSharp.CadDocument.Layouts) | The collection of all layouts in the drawing. | 
| `LineTypesTable` | [LineTypes](ACadSharp.CadDocument.LineTypes) | The collection of all line types in the drawing. | 
| `MLeaderStyleCollection` | [MLeaderStyles](ACadSharp.CadDocument.MLeaderStyles) | The collection of all Multi leader styles in the drawing. | 
| `MLineStyleCollection` | [MLineStyles](ACadSharp.CadDocument.MLineStyles) | The collection of all Multi line styles in the drawing. | 
| `BlockRecord` | [ModelSpace](ACadSharp.CadDocument.ModelSpace) | Model space block record containing the drawing | 
| `BlockRecord` | [PaperSpace](ACadSharp.CadDocument.PaperSpace) | Default paper space of the model | 
| `PdfDefinitionCollection` | [PdfDefinitions](ACadSharp.CadDocument.PdfDefinitions) | The collection of all images in the drawing. | 
| `CadDictionary` | [RootDictionary](ACadSharp.CadDocument.RootDictionary) | Root dictionary of the document. | 
| `ScaleCollection` | [Scales](ACadSharp.CadDocument.Scales) | The collection of all scales in the drawing. | 
| `CadSummaryInfo` | [SummaryInfo](ACadSharp.CadDocument.SummaryInfo) | Accesses drawing properties such as the Title, Subject, Author, and Keywords properties. | 
| `TextStylesTable` | [TextStyles](ACadSharp.CadDocument.TextStyles) | The collection of all text styles in the drawing. | 
| `UCSTable` | [UCSs](ACadSharp.CadDocument.UCSs) | The collection of all user coordinate systems (UCSs) in the drawing. | 
| `ViewsTable` | [Views](ACadSharp.CadDocument.Views) | The collection of all views in the drawing. | 
| `VPortsTable` | [VPorts](ACadSharp.CadDocument.VPorts) | The collection of all vports in the drawing. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Void` | [CreateDefaults](ACadSharp.CadDocument.CreateDefaults) | Create the default entries and objects for the <see cref="T:ACadSharp.CadDocument" />. | 
| `CadObject` | [GetCadObject(System.UInt64)](ACadSharp.CadDocument.GetCadObject(System.UInt64)) | Gets an object in the document by it's handle | 
| `T` | [GetCadObject\<T\>(System.UInt64)](ACadSharp.CadDocument.GetCadObject_T_(System.UInt64)) | Gets an object in the document by it's handle | 
| `T` | [GetCurrent\<T\>](ACadSharp.CadDocument.GetCurrent_T_) | Retrieves the current object of the specified type from the document's configuration. | 
| `Void` | [RestoreHandles](ACadSharp.CadDocument.RestoreHandles) | Reassign all the handles in the document to avoid the variable <see cref="P:ACadSharp.Header.CadHeader.HandleSeed" /> to grow past its limit. | 
| `Void` | [SetCurrent\<T\>(T)](ACadSharp.CadDocument.SetCurrent_T_(T)) | This method sets the current configurable object of the specified type in the document's configuration. | 
| `Boolean` | [TryGetCadObject\<T\>(System.UInt64, T@)](ACadSharp.CadDocument.TryGetCadObject_T_(System.UInt64,_T@)) | Gets an object in the document by it's handle | 
| `Void` | [UpdateCollections(System.Boolean)](ACadSharp.CadDocument.UpdateCollections(System.Boolean)) | Updates the collections in the document and link them to it's dictionary. | 
| `Void` | [UpdateDxfClasses(System.Boolean)](ACadSharp.CadDocument.UpdateDxfClasses(System.Boolean)) | Updates the <see cref="T:ACadSharp.Classes.DxfClass" /> in the document and their instance count. | 

