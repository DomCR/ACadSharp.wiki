# CadReaderConfiguration Class

Base configuration for all the <see cref="T:ACadSharp.IO.CadReaderBase`1" /> classes.

## Definition

**Namespace:** [ACadSharp.IO](ACadSharp.IO)

**C#**

```C#
public abstractclass CadReaderConfiguration
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Boolean` | [Failsafe](ACadSharp.IO.CadReaderConfiguration.Failsafe) | The reader will try to continue when an exception is thrown | 
| `Boolean` | [KeepUnknownEntities](ACadSharp.IO.CadReaderConfiguration.KeepUnknownEntities) | The reader will try to read and add to the document all <see cref="F:ACadSharp.ObjectType.UNLISTED" /> that are linked to a <see cref="T:ACadSharp.Classes.DxfClass" /> 
which may be a proxy or an entity that is not yet supported by ACadSharp, default value is set to false. | 
| `Boolean` | [KeepUnknownNonGraphicalObjects](ACadSharp.IO.CadReaderConfiguration.KeepUnknownNonGraphicalObjects) | The reader will try to read and add to the document all <see cref="F:ACadSharp.ObjectType.UNLISTED" /> that are linked to a <see cref="T:ACadSharp.Classes.DxfClass" /> 
which may be a proxy or an NonGraphicalObject that is not yet supported by ACadSharp, default value is set to false. | 

