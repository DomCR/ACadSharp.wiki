# IVertex Class



## Definition

**Namespace:** [ACadSharp.Entities](ACadSharp.Entities)

**C#**

```C#
public interface IVertex
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Double` | [Bulge](ACadSharp.Entities.IVertex.Bulge) | The bulge is the tangent of one fourth the included angle for an arc segment, made negative if the arc goes clockwise from the start point to the endpoint.A bulge of 0 indicates a straight segment, and a bulge of 1 is a semicircle | 
| `IVector` | [Location](ACadSharp.Entities.IVertex.Location) | Location point (in OCS when 2D, and WCS when 3D) | 

