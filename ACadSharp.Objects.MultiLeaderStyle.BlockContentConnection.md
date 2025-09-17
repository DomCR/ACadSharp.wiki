# BlockContentConnection Property

Gets or sets a value indicating whether the multileader connects to the content-block extents
or to the content-block base point.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.BlockContentConnection" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContentConnection" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public BlockContentConnectionType BlockContentConnection { get; set; }
```

### Property Value

BlockContentConnectionType

