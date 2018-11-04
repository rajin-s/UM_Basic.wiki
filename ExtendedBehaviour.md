# `UModules::Basic` ExtendedBehaviour

### Basic usability extensions to MonoBehaviour

## Fields
```C#
private Transform _transform
```
> Redefined transform property to get Transform component on first reference, then return cached value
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
> Call Initialize on Awake event
---
```C#
public void Printf(...)
```
> Debug log function that automatically formats output. Adds class name to start of message, and caller name on second line

| arguments |    |
| ----------| -- |
| `string format` | Message string, including format placeholders `{0}`, `{1}`, etc. |
|`params object[] args` | Objects that get passed to `string.Format` |

## Example usage
```C#
using UnityEngine;
using UModules;
public class CoolScript : ExtendedBehaviour
{
    public override void Initialize()
    {
        // Initialize is called on Awake
        Printf("{0} just initialized!", name);
    }
    public void Update()
    {
        // transform only calls GetComponent on the first access!
        transform.position += Vector2.right * Time.deltaTime;
    }
}
```