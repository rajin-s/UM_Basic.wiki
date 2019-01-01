# [`UModules::Basic`](Home) Reference&lt;T&gt;
_UModules.Reference<T>_
> Generic class for storing a single value in a referencable structure

## Fields
```C#
private T value
```
> The stored value

## Methods
```C#
public T Set(...)
```
> Set the stored value

| parameters |    |
| ---------- | -- |
| `T? newValue` | The new value to store |
| _returns_ | The new value |

---
```C#
public static T op_Implicit(...)
```
> Implicitly convert a Reference object into its stored value

| parameters |    |
| ---------- | -- |
| `T? reference` | The Reference object to convert |

