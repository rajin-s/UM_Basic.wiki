# [`UModules::Basic`](Home) ButtonAttribute
_UModules.ButtonAttribute_
> Attribute to create a simple button that calls a method through SendMessage

## Fields
```C#
public string methodName
```
> The name of the method to call

---
```C#
public string displayName
```
> The text to display on the button in the inspector

---
```C#
public bool groupHorizontal
```
> Should the button be grouped on the same line as the property it's attached to?

## Methods
```C#
T? Invoke(UnityEngine.MonoBehaviour)
```
> Call SendMessage on a given target with the button's method name

| parameters |    |
| ---------- | -- |
| `MonoBehaviour target` | The MonoBehaviour to send the message to |
