# Quaternion Class

Four dimensional vector which is used to efficiently rotate an object about the (x,y,z) vector by the angle theta, where w = cos(theta/2).

## Definition

**Namespace:** [CSMath](CSMath)

**C#**

```C#
DefaultMemberAttribute
public sealedstruct Quaternion
```

## Properties

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `UInt32` | [Dimension](CSMath.Quaternion.Dimension) | Get the dimension of the <see cref="T:CSMath.IVector" />. | 
| `Double` | [Item](CSMath.Quaternion.Item(System.Int32)) | Value of the coordinate at the specified index. | 
| `Double` | [W](CSMath.Quaternion.W) | Specifies the rotation component of the Quaternion. | 
| `Double` | [X](CSMath.Quaternion.X) | Specifies the X-value of the vector component of the Quaternion. | 
| `Double` | [Y](CSMath.Quaternion.Y) | Specifies the Y-value of the vector component of the Quaternion. | 
| `Double` | [Z](CSMath.Quaternion.Z) | Specifies the Z-value of the vector component of the Quaternion. | 

## Methods

| Returns | Name | Summary | 
| :-: | :- | :- | 
| `Boolean` | [Equals(CSMath.Quaternion, System.Int32)](CSMath.Quaternion.Equals(CSMath.Quaternion,_System.Int32)) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | [Equals(CSMath.Quaternion)](CSMath.Quaternion.Equals(CSMath.Quaternion)) |  | 
| `XYZ` | [ToEulerAngles](CSMath.Quaternion.ToEulerAngles) | Get the Euler angles, in radians, for this quaternion. | 
| `Matrix4` | [ToMatrix](CSMath.Quaternion.ToMatrix) | Create a rotation matrix | 
| `String` | [ToString](CSMath.Quaternion.ToString) |  | 

