# BoundingBox Class

Bounding box representation aligned to XYZ axis.

## Definition

**Namespace:** [CSMath](CSMath)

**C#**

```C#
public sealedstruct BoundingBox
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [Center](CSMath.BoundingBox.Center) | Center of the box. | 
| `BoundingBoxExtent` | [Extent](CSMath.BoundingBox.Extent) |  | 
| `XYZ` | [Max](CSMath.BoundingBox.Max) | Get the max corner of the bounding box. | 
| `XYZ` | [Min](CSMath.BoundingBox.Min) | Get the min corner of the bounding box. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `BoundingBox` | [Merge(CSMath.BoundingBox)](CSMath.BoundingBox.Merge(CSMath.BoundingBox)) | Merge 2 boxes into the common one. | 
| `BoundingBox` | [Move(CSMath.XYZ)](CSMath.BoundingBox.Move(CSMath.XYZ)) | Move the bounding box the amount of specified units. | 

