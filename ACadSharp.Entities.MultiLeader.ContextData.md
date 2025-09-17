# ContextData Property

Gets the embedded <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> object
contains the multileader content (block/text) and the leaders.

## Remarks

<para>
The embedded <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> object is used
if the <see cref="P:ACadSharp.Entities.MultiLeader.EnableAnnotationScale" /> property is <b>false</b>.
If <see cref="P:ACadSharp.Entities.MultiLeader.EnableAnnotationScale" /> is <b>true</b> an alternate
<see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> object with the respective
scaling value that is linked via the <see cref="P:ACadSharp.CadObject.XDictionary" />
property.
</para>
<para>
Note: The properties of the various <see cref="T:ACadSharp.Objects.MultiLeaderObjectContextData" /> objects
are currently not synchronized.
</para>

## Definition

**Namespace:** [ACadSharp.Entities.MultiLeader](ACadSharp.Entities.MultiLeader)

**C#**

```C#
public MultiLeaderObjectContextData ContextData { get; }
```

### Property Value

MultiLeaderObjectContextData

