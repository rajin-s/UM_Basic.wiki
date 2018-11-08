# [`UModules::Basic`](Home) DontShowIfAttributeDrawer
_UModules.Editor.DontShowIfAttributeDrawer_
> Property drawer to display a property based on the value of another

## Methods
```C#
T? CheckTargetProperty(UnityEditor.SerializedObject)
```
> Check if the target property is false.
Defaults to true if property does not exist.

| parameters |    |
| ---------- | -- |
| `T? target` | The serialized object to check on |
| _returns_ | The negated value of the target property if it exists, true otherwise |
---
```C#
T? OnGUI(UnityEngine.Rect,UnityEditor.SerializedProperty,UnityEngine.GUIContent)()
```
> Draw the property if the reference value is false

---
```C#
T? GetPropertyHeight(UnityEditor.SerializedProperty,UnityEngine.GUIContent)()
```
> Get the property height (0 if not displayed)

