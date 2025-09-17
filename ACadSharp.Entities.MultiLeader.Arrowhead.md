# Arrowhead Property

Gets or sets a <see cref="T:ACadSharp.Tables.BlockRecord" /> representing the arrowhead
(see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.Arrowhead" />) to be displayed with every leader line.
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.Arrowhead" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.

## Remarks

The value for all leader lines can be overridden for each individual leader line by the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.Arrowhead" /> property when the
<see cref="F:ACadSharp.Objects.LeaderLinePropertOverrideFlags.Arrowhead" /> flag is set in the
<see cref="P:ACadSharp.Objects.MultiLeaderObjectContextData.LeaderLine.OverrideFlags" /> property.

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
DxfCodeValueAttribute
public BlockRecord Arrowhead { get; set; }
```

### Property Value

BlockRecord

