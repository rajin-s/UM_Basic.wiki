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
T? Get&lt;T&gt;(...)
```
> Get a cached component value if it has been set, otherwise set the given variable using GetComponent. Used to implement call-by-need variables.

| parameters |    |
| ---------- | -- |
| `ref T:Component target` | A reference to the variable to check/set (type is infered from variable type) |
| `bool warnIfNotFound` | Should a warning be printed if the component couldn't be found? |
| _returns_ | Component attached to this object that is the same type as the target variable |

___Example usage___
```C#
private BoxCollider _box;
public BoxCollider Box { get { return Get(_box); } }


```---
```C#
T? GetInChildren&lt;T&gt;(...)
```
> Get a cached component value if it has been set, otherwise set the given variable using GetComponentInChildren. Used to implement call-by-need variables.

| parameters |    |
| ---------- | -- |
| `ref T:Component target` | A reference to the variable to check/set (type is infered from variable type) |
| `bool warnIfNotFound` | Should a warning be printed if the component couldn't be found? |
| _returns_ | Component attached to this object or one of its children that is the same type as the target variable |

___Example usage___
```C#
private BoxCollider _box;
public BoxCollider Box { get { return GetInChildren(_box); } }


```---
```C#
T? GetInParent&lt;T&gt;(...)
```
> Get a cached component value if it has been set, otherwise set the given variable using GetComponentInParent. Used to implement call-by-need variables.

| parameters |    |
| ---------- | -- |
| `ref T:Component target` | A reference to the variable to check/set (type is infered from variable type) |
| `bool warnIfNotFound` | Should a warning be printed if the component couldn't be found? |
| _returns_ | Component attached to this object or one of its ancestors that is the same type as the target variable |

___Example usage___
```C#
private BoxCollider _box;
public BoxCollider Box { get { return GetInParent(_box); } }


```---
```C#
public void Printf(...)
```
> Debug log function that automatically formats output.
Adds class name to start of message, and caller name on second line

| parameters |    |
| ---------- | -- |
| `string format` |  |
| `params object[] args` |  |

---
```C#
public void Warnf(...)
```
> Debug log Warning function that automatically formats output.
Adds class name to start of message, and caller name on second line

| parameters |    |
| ---------- | -- |
| `string format` |  |
| `params object[] args` |  |

