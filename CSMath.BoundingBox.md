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
| `Double` | [Height](CSMath.BoundingBox.Height) |  | 
| `XYZ` | [Max](CSMath.BoundingBox.Max) | Get the max corner of the bounding box. | 
| `XYZ` | [Min](CSMath.BoundingBox.Min) | Get the min corner of the bounding box. | 
| `Double` | [Width](CSMath.BoundingBox.Width) |  | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Boolean` | [IsIn(CSMath.BoundingBox, System.Boolean@)](CSMath.BoundingBox.IsIn(CSMath.BoundingBox,_System.Boolean@)) | Checks if the given box is in the bounds of this box. | 
| `Boolean` | [IsIn(CSMath.BoundingBox)](CSMath.BoundingBox.IsIn(CSMath.BoundingBox)) | Checks if the given box is in the bounds of this box. | 
| `Boolean` | [IsIn(CSMath.XYZ)](CSMath.BoundingBox.IsIn(CSMath.XYZ)) | Checks if the point is in the bounds of the box. | 
| `BoundingBox` | [Merge(CSMath.BoundingBox)](CSMath.BoundingBox.Merge(CSMath.BoundingBox)) | Merge 2 boxes into the common one. | 
| `BoundingBox` | [Move(CSMath.XYZ)](CSMath.BoundingBox.Move(CSMath.XYZ)) | Move the bounding box the amount of specified units. | 

