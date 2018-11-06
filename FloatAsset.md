# [`UModules::Basic`](Home) FloatAsset
_UModules.FloatAsset_
> Reusable asset to hold a single floating point number.
Many behaviors can share a reference to this number, thus it can be changed in just one location to affect anything referencing it.
Also supports being set during a play session while retaining its original value on subsequent sessions.

## Fields
```C#
T? value
```
> The original stored value

---
```C#
T? overrideValue
```
> The value to use after calling Set

## Methods
```C#
T? Set(System.Single)
```
> Override the value set in editor with a new value.
(Setting value directly changes the serialized object, Set will only change the object's value for a single session.)

| parameters |    |
| ---------- | -- |
| `T? newValue` | Override value to store || _returns_ |  |---
```C#
T? op_Implicit(UModules.FloatAsset)~System.Single
```
> Implicitly convert a FloatAsset to a float.
Uses the override value created by Set if it exists, otherwise just the base stored value.

| parameters |    |
| ---------- | -- |
| `T? floatAsset` | The asset to convert |