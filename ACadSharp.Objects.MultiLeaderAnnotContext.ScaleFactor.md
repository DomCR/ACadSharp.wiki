# ScaleFactor Property

Gets or sets a scale factor (see <see cref="P:ACadSharp.Objects.MultiLeaderStyle.ScaleFactor" />).
This property overrides the value from <see cref="T:ACadSharp.Objects.MultiLeaderStyle" />
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.ScaleFactor" /> flag is set (see
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property).
The scale factor is applied by AutoCAD.

## Remarks

<para>
The following properties entered in AutoCAD are multiplied with this scale factor:
</para>
<see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.ArrowheadSize" />, <see cref="P:ACadSharp.Entities.MultiLeader.LandingDistance" />, <see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.LandingGap" />,
<see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.TextHeight" />, and the elements of <see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.BlockContentScale" />.
<para>
The <see cref="P:ACadSharp.Objects.MultiLeaderAnnotContext.ContentBasePoint" /> is adjusted.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderAnnotContext](ACadSharp.Objects.MultiLeaderAnnotContext)

**C#**

```C#
DxfCodeValueAttribute
public Double ScaleFactor { get; set; }
```

### Property Value

Double

