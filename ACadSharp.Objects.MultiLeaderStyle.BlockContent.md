# BlockContent Property

Gets a <see cref="T:ACadSharp.Tables.BlockRecord" /> containing elements
to be drawn as content for the multileader.

## Remarks

<para>
Thw standard content block can be overridden by the <see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.BlockContent" />
property when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.BlockContent" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public BlockRecord BlockContent { get; set; }
```

### Property Value

BlockRecord

