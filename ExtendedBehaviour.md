# [`UModules::Basic`](Home) ExtendedBehaviour
_UModules.ExtendedBehaviour_
> Basic usability extensions to MonoBehaviour

## Fields
```C#
T? _transform
```
> Cached Transform component, if it has been gotten yet

---
```C#
T? transform
```
> Redefined transform property to get Transform component on first reference, then return cached value

## Methods
```C#
T? Initialize()
```
> Child classes can implement initialization here

---
```C#
T? Awake()
```
> Call initialize on Awake

---
```C#
T? Printf(System.String,System.Object[])
```
> Debug log function that automatically formats output.
Adds class name to start of message, and caller name on second line

| parameters |    |
| ---------- | -- |
| `T? format` |  |
| `T? args` |  |