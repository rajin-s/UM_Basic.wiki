# [`UModules::Basic`](Home) CurveAssetExtensionMethods
_UModules.CurveAssetExtensionMethods_
> Extension method container for existing classes to work nicely with Curve Assets

> _see: CurveAsset
_## Methods
```C#
public static void RunCurve(UnityEngine.MonoBehaviour,UModules.CurveAsset,System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
```
> Extension method to start a curve's Run routine on a given MonoBehaviour

> _see: CurveAsset.Run(System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
_| parameters |    |
| ---------- | -- |
| `this MonoBehaviour behaviour` | The behaviour to start the routine on |
| `CurveAsset curve` | The curve to get the routine from |
| `float duration` | Inverse scale factor for input time |
| `float scale` | Scale factor for curve value |
| `Action(float) callback` | Callback action that takes an input float value |
| `Action() onStart` | Action run before curve evaluation begins |
| `Action() onEnd` | Action run after curve evaluation finishes |
---
```C#
public static void RunCurve(UnityEngine.MonoBehaviour,UModules.CurveAsset,System.Single,System.Single,System.Action{System.Single})
```
> Extension method to start a curve's Run routine on a given MonoBehaviour

> _see: CurveAsset.Run(System.Single,System.Single,System.Action{System.Single})
_| parameters |    |
| ---------- | -- |
| `this MonoBehaviour behaviour` | The behaviour to start the routine on |
| `CurveAsset curve` | The curve to get the routine from |
| `float duration` | Inverse scale factor for input time |
| `float scale` | Scale factor for curve value |
| `Action(float) callback` | Callback action that takes an input float value |
---
```C#
public static void RunCurve(UnityEngine.MonoBehaviour,UModules.CurveAsset,System.Action{System.Single},System.Action,System.Action)
```
> Extension method to start a curve's Run routine on a given MonoBehaviour

> _see: CurveAsset.Run(System.Action{System.Single},System.Action,System.Action)
_| parameters |    |
| ---------- | -- |
| `this MonoBehaviour behaviour` | The behaviour to start the routine on |
| `CurveAsset curve` | The curve to get the routine from |
| `Action(float) callback` | Callback action that takes an input float value |
| `Action() onStart` | Action run before curve evaluation begins |
| `Action() onEnd` | Action run after curve evaluation finishes |
---
```C#
public static void RunCurve(UnityEngine.MonoBehaviour,UModules.CurveAsset,System.Action{System.Single})
```
> Extension method to start a curve's Run routine on a given MonoBehaviour

> _see: CurveAsset.Run(System.Action{System.Single})
_| parameters |    |
| ---------- | -- |
| `this MonoBehaviour behaviour` | The behaviour to start the routine on |
| `CurveAsset curve` | The curve to get the routine from |
| `Action(float) callback` | Callback action that takes an input float value |
