# [`UModules::Basic`](Home) OnlyShowIfAttribute
_UModules.OnlyShowIfAttribute_
> Attribute to only display a property when a given serialized property is equal to some constant value (checks if true by default)

## Fields
```C#
public string propertyName
```
> The name of the serialized property to check

---
```C#
public object referenceObject
```
> The object to compare the serialized property to

## Example usage
```C#
using UModules;
public class Foo : ExtendedBehaviour
{
    [SerializeField]
    private bool showAdditionalValues = false;

    [OnlyShowIf("showAdditionalValues")]
    public float param1;

    [OnlyShowIf("showAdditionalValues")]
    public int param2, param3, param4;

    [SerializeField]
    [Range(1, 2)]
    private int dimensions = 1;
    
    [OnlyShowIf("dimensions", 1)]
    public float value1D;

    [OnlyShowIf("dimensions", 2)]
    public Vector2 value2D;
}

```