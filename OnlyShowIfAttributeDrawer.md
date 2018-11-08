# [`UModules::Basic`](Home) OnlyShowIfAttributeDrawer
_UModules.Editor.OnlyShowIfAttributeDrawer_
> Property drawer to display a property based on the value of another

## Methods
```C#
T? CheckTargetProperty(UnityEditor.SerializedObject)
```
> Check if the target property is true.
Defaults to true if property does not exist.

| parameters |    |
| ---------- | -- |
| `T? target` | The serialized object to check on |
| _returns_ | The value of the target property if it exists, true otherwise |
---
```C#
T? OnGUI(UnityEngine.Rect,UnityEditor.SerializedProperty,UnityEngine.GUIContent)()
```
> Draw the property if the reference value is true

---
```C#
T? GetPropertyHeight(UnityEditor.SerializedProperty,UnityEngine.GUIContent)()
```
> Get the property height (0 if not displayed)

