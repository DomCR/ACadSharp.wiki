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
| `XYZ` | [EulerRotation](CSMath.Transform.EulerRotation) | Rotation in Euler angles, the value is in radians. | 
| `Matrix4` | [Matrix](CSMath.Transform.Matrix) | Transform matrix. | 
| `Quaternion` | [Quaternion](CSMath.Transform.Quaternion) | Rotation represented in quaternion form. | 
| `XYZ` | [Scale](CSMath.Transform.Scale) | Scale applied in the transformation. | 
| `XYZ` | [Translation](CSMath.Transform.Translation) | Rotation in Euler angles, the value is in radians. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `XYZ` | [ApplyRotation(CSMath.XYZ)](CSMath.Transform.ApplyRotation(CSMath.XYZ)) |  | 
| `XYZ` | [ApplyScale(CSMath.XYZ)](CSMath.Transform.ApplyScale(CSMath.XYZ)) |  | 
| `XYZ` | [ApplyTransform(CSMath.XYZ, System.Boolean)](CSMath.Transform.ApplyTransform(CSMath.XYZ,_System.Boolean)) | Apply transform to a <see cref="T:CSMath.XYZ" />. | 
| `XYZ` | [ApplyTranslation(CSMath.XYZ)](CSMath.Transform.ApplyTranslation(CSMath.XYZ)) |  | 
| `Boolean` | [TryDecompose(CSMath.XYZ@, CSMath.XYZ@, CSMath.Quaternion@)](CSMath.Transform.TryDecompose(CSMath.XYZ@,_CSMath.XYZ@,_CSMath.Quaternion@)) | Try to decompose the transform into it's components. | 

