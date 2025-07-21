# ScaleFactor Property

Gets or sets the overall scale factor applied to dimensioning variables that specify
sizes, distances, or offsets
(see DIMSCALE System Variable).

## Remarks

<para>
This ScaleFactor does not affect measured lengths, coordinates, or angles.
</para><para>
Use <i>ScaleFactor</i> to control the overall scale of dimensions. However, if the current
dimension style is annotative, <i>ScaleFactor</i> is automatically set to zero and the
dimension scale is controlled by the CANNOSCALE system variable. <i>ScaleFactor</i> cannot
be set to a non-zero value when using annotative dimensions.
</para><para>
Also affects the leader objects with the LEADER command.
</para><para>
Use MLEADERSCALE to scale multileader objects created with the MLEADER command.
</para>

## Definition

**Namespace:** [ACadSharp.Tables.DimensionStyle](ACadSharp.Tables.DimensionStyle)

**C#**

```C#
DxfCodeValueAttribute
public Double ScaleFactor { get; set; }
```

### Property Value

Double

## Value

<para>
<b>1.0</b>
</para><para>
A reasonable default value is computed based on the scaling between the current
model space viewport and paper space. If you are in paper space or model space
and not using the paper space feature, the scale factor is 1.0.
</para><para>
<b>&gt;0</b>
</para><para>
A scale factor is computed that leads text sizes, arrowhead sizes, and other scaled
distances to plot at their face values.
</para>

