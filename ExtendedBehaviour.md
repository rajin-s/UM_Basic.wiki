# [`UModules::Basic`](Home) ExtendedBehaviour
_UModules.ExtendedBehaviour_
> Basic usability extensions to MonoBehaviour

## Fields
```C#
private Transform _transform
```
> Cached Transform component, if it has been gotten yet

---
```C#
new public Transform transform
```
> Redefined transform property to get Transform component on first reference, then return cached value

## Methods
```C#
public virtual void Initialize()
```
> Child classes can implement initialization here

---
```C#
protected void Awake()
```
> Call initialize on Awake

---
```C#
public void Printf(System.String,System.Object[])
```
> Debug log function that automatically formats output.
Adds class name to start of message, and caller name on second line

| parameters |    |
| ---------- | -- |
| `string format` |  |
| `params object[] args` |  |
