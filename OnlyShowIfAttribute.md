# [`UModules::Basic`](Home) OnlyShowIfAttribute
_UModules.OnlyShowIfAttribute_
> Attribute to only display a property when a given serialized property is true

## Fields
```C#
public string propertyName
```
> The name of the serialized property to check

___Example usage___
```C#
using UModules;
public class Foo : ExtendedBehaviour
{
    [SerializeField]
    private bool showAdditionalValues = false;

    [OnlyShowIf("showAdditionalValues")]
    public float value1;

    [OnlyShowIf("showAdditionalValues")]
    public int value2, value3, value4;
}

```