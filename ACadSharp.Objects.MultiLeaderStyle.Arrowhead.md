# Arrowhead Property

Gets or sets a <see cref="T:ACadSharp.Tables.BlockRecord" /> representing the arrowhead
to be displayed with every leader line.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.Arrowhead" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.Arrowhead" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.Arrowhead" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.Arrowhead" /> flag is set in the 
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public BlockRecord Arrowhead { get; set; }
```

### Property Value

BlockRecord

