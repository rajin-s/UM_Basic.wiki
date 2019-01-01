# [`UModules::Basic`](Home) DontShowIfAttribute
_UModules.DontShowIfAttribute_
> Attribute to only display a property when a given serialized property is false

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
    private bool useSimpleMode = true;

    [DontShowIf("useSimpleMode")]
    public float value1;

    [DontShowIf("useSimpleMode")]
    public int value2, value3, value4;
}

```