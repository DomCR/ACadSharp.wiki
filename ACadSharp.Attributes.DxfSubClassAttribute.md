# DxfSubClassAttribute Class

Mark the class as a dxf class equivalent

## Definition

**Namespace:** [ACadSharp.Attributes](ACadSharp.Attributes)

**C#**

```C#
AttributeUsageAttribute
[AttributeUsage(Class), Inherited = false)]
public sealedclass DxfSubClassAttribute
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `String` | [ClassName](ACadSharp.Attributes.DxfSubClassAttribute.ClassName) | Dxf class name | 
| `Boolean` | [IsEmpty](ACadSharp.Attributes.DxfSubClassAttribute.IsEmpty) | Flag to mark the classes that don't contain any properties by itself, they are only a base for the subclasses | 

