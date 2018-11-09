# [`UModules::Basic`](Home) CurveAsset
_UModules.CurveAsset_
> Reusable asset to hold spline curve data using a Unity AnimationCurve

## Fields
```C#
private AnimationCurve curve
```
> Unity AnimationCurve data

---
```C#
private float defaultScale
```
> Default scale value used when evaluating

---
```C#
private float defaultDuration
```
> Default duration value used when evaluating

---
```C#
public float Scale
```
> Public readonly property for default scale

---
```C#
public float Duration
```
> Public readonly property for default duration

## Methods
```C#
public float Evaluate(System.Single,System.Single,System.Single)
```
> Evaluate the curve at the given time with respect to the given scale and duration
Time is clamped between 0 and duration

| parameters |    |
| ---------- | -- |
| `float t` | Input time |
| `float duration` | Inverse scale factor for input time |
| `float scale` | Scale factor for curve value |
| _returns_ | scale * curve(t / duration) |
---
```C#
public float Evaluate(System.Single)
```
> Call Evaluate using the default scale and duration values

> _see: CurveAsset.Evaluate(System.Single,System.Single,System.Single)
_| parameters |    |
| ---------- | -- |
| `float t` | Input time |
| _returns_ | scale * curve(t / duration) |
---
```C#
public float EvaluateUnclamped(System.Single,System.Single,System.Single)
```
> Evaluate the curve at the given time with respect to the given scale and duration
Time is not clamped between 0 and duration

| parameters |    |
| ---------- | -- |
| `float t` | Input time |
| `float duration` | Inverse scale factor for input time |
| `float scale` | Scale factor for curve value |
| _returns_ | scale * curve(t / duration) |
---
```C#
public float EvaluateUnclamped(System.Single)
```
> Call EvaluateUnclamped using the default scale and duration values

> _see: CurveAsset.EvaluateUnclamped(System.Single,System.Single,System.Single)
_| parameters |    |
| ---------- | -- |
| `float t` | Input time |
| _returns_ | scale * curve(t / duration) |
---
```C#
public IEnumerator Run(System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time, with added actions called before and after evaluation

| parameters |    |
| ---------- | -- |
| `float duration` | Inverse scale factor for input time |
| `float scale` | Scale factor for curve value |
| `Action(float) callback` | Callback action that takes an input float value |
| `Action() onStart` | Action run before curve evaluation begins |
| `Action() onEnd` | Action run after curve evaluation finishes |
| _returns_ | The generated routine |
---
```C#
T? Run(System.Single,System.Single,System.Action{System.Single})
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time

> _see: CurveAsset.Run(System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
_| parameters |    |
| ---------- | -- |
| `float duration` | Inverse scale factor for input time |
| `float scale` | Scale factor for curve value |
| `Action(float) callback` | Callback action that takes an input float value |
| _returns_ | The generated routine |
---
```C#
T? Run(System.Action{System.Single},System.Action,System.Action)
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time, with added actions called before and after evaluation

> _see: CurveAsset.Run(System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
_| parameters |    |
| ---------- | -- |
| `Action(float) callback` | Callback action that takes an input float value |
| `Action() onStart` | Action run before curve evaluation begins |
| `Action() onEnd` | Action run after curve evaluation finishes |
| _returns_ | The generated routine |
---
```C#
T? Run(System.Action{System.Single})
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time

> _see: CurveAsset.Run(System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
_| parameters |    |
| ---------- | -- |
| `float callback` | Callback action that takes an input float value |
| _returns_ | The generated routine |
