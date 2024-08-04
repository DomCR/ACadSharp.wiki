# EnableDogleg Property

Gets or sets a value indicating that leader lines are to be drawn with a dogleg.

## Remarks

<para>
This value can be overridden by the <see cref="P:ACadSharp.Entities.MultiLeader.EnableDogleg" /> property
when the <see cref="F:ACadSharp.Entities.MultiLeaderPropertyOverrideFlags.EnableDogleg" /> flag is set in the
<see cref="P:ACadSharp.Entities.MultiLeader.PropertyOverrideFlags" /> property.
</para><para>
Note that this setting has no effect when the <see cref="P:ACadSharp.Objects.MultiLeaderStyle.TextAttachmentDirection" />
is <see cref="F:ACadSharp.TextAttachmentDirectionType.Vertical" />.
</para>

## Definition

**Namespace:** [ACadSharp.Objects.MultiLeaderStyle](ACadSharp.Objects.MultiLeaderStyle)

**C#**

```C#
DxfCodeValueAttribute
public Boolean EnableDogleg { get; set; }
```

### Property Value

Boolean

