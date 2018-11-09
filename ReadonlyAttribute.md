# [`UModules::Basic`](Home) ReadonlyAttribute
_UModules.ReadonlyAttribute_
> Attribute to display a property but disable editing

## Example usage
```C#
using UModules;
public class Foo : ExtendedBehaviour
{
    public float editableValue;

    [Readonly]
    public float uneditableValue;
}

```