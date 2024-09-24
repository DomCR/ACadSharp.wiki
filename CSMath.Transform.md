# Transform Class

Contains the information for translate/scale/rotation or transform matrix to apply to a geometric shape.

## Definition

**Namespace:** [CSMath](CSMath)

**C#**

```C#
public class Transform
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [EulerRotation](CSMath.Transform.EulerRotation) | Rotation in Euler angles, the value is in degrees. | 
| `Matrix4` | [Matrix](CSMath.Transform.Matrix) | Transform matrix. | 
| `Quaternion` | [Quaternion](CSMath.Transform.Quaternion) | Rotation represented in quaternion form. | 
| `XYZ` | [Scale](CSMath.Transform.Scale) | Scale applied in the transformation. | 
| `XYZ` | [Translation](CSMath.Transform.Translation) | Translation applied in the transformation. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [ApplyTransform(CSMath.XYZ, System.Boolean)](CSMath.Transform.ApplyTransform(CSMath.XYZ,_System.Boolean)) | Apply transform to a <see cref="T:CSMath.XYZ" />. | 
| `Boolean` | [TryDecompose(CSMath.XYZ@, CSMath.XYZ@, CSMath.Quaternion@)](CSMath.Transform.TryDecompose(CSMath.XYZ@,_CSMath.XYZ@,_CSMath.Quaternion@)) | Try to decompose the transform into it's components. | 

