# [`UModules::Basic`](Home) FloatAsset
_UModules.FloatAsset_
> Reusable asset to hold a single floating point number.
Many behaviors can share a reference to this number, thus it can be changed in just one location to affect anything referencing it.
Also supports being set during a play session while retaining its original value on subsequent sessions.

## Fields
```C#
private float value
```
> The original stored value

---
```C#
private float? overrideValue
```
> The value to use after calling Set

## Methods
```C#
public float Set(System.Single)
```
> Override the value set in editor with a new value.
(Setting value directly changes the serialized object, Set will only change the object's value for a single session.)

| parameters |    |
| ---------- | -- |
| `float newValue` | Override value to store |
| _returns_ | The new value |
---
```C#
public static op_Implicit(UModules.FloatAsset)~System.Single
```
> Implicitly convert a FloatAsset to a float.
Uses the override value created by Set if it exists, otherwise just the base stored value.

| parameters |    |
| ---------- | -- |
| `FloatAsset floatAsset` | The asset to convert |
