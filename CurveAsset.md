# [UModules::`Basic`](Home) CurveAsset
_UModules.CurveAsset_
> Reusable asset to hold spline curve data using a Unity AnimationCurve

## Fields
```C#
T? curve
```
> Unity AnimationCurve data

---
```C#
T? defaultScale
```
> Default scale value used when evaluating

---
```C#
T? defaultDuration
```
> Default duration value used when evaluating

---
```C#
T? Scale
```
> Public readonly property for default scale

---
```C#
T? Duration
```
> Public readonly property for default duration

## Methods
```C#
T? Evaluate(System.Single,System.Single,System.Single)
```
> Evaluate the curve at the given time with respect to the given scale and duration
Time is clamped between 0 and duration

| parameters |    |
| ---------- | -- |
| `T? t` | Input time |
| `T? duration` | Inverse scale factor for input time |
| `T? scale` | Scale factor for curve value || _returns_ | scale * curve(t / duration) |---
```C#
T? Evaluate(System.Single)
```
> Call Evaluate using the default scale and duration values

| parameters |    |
| ---------- | -- |
| `T? t` | Input time || _returns_ | scale * curve(t / duration) |---
```C#
T? EvaluateUnclamped(System.Single,System.Single,System.Single)
```
> Evaluate the curve at the given time with respect to the given scale and duration
Time is not clamped between 0 and duration

| parameters |    |
| ---------- | -- |
| `T? t` | Input time |
| `T? duration` | Inverse scale factor for input time |
| `T? scale` | Scale factor for curve value || _returns_ | scale * curve(t / duration) |---
```C#
T? EvaluateUnclamped(System.Single)
```
> Call EvaluateUnclamped using the default scale and duration values

| parameters |    |
| ---------- | -- |
| `T? t` | Input time || _returns_ | scale * curve(t / duration) |---
```C#
T? Run(System.Single,System.Single,System.Action{System.Single},System.Action,System.Action)
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time, with added actions called before and after evaluation

| parameters |    |
| ---------- | -- |
| `T? duration` | Inverse scale factor for input time |
| `T? scale` | Scale factor for curve value |
| `T? callback` | Callback action that takes an input float value |
| `T? onStart` | Action run before curve evaluation begins |
| `T? onEnd` | Action run after curve evaluation finishes || _returns_ | The generated routine |---
```C#
T? Run(System.Single,System.Single,System.Action{System.Single})
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time

| parameters |    |
| ---------- | -- |
| `T? duration` | Inverse scale factor for input time |
| `T? scale` | Scale factor for curve value |
| `T? callback` | Callback action that takes an input float value || _returns_ | The generated routine |---
```C#
T? Run(System.Action{System.Single},System.Action,System.Action)
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time, with added actions called before and after evaluation

| parameters |    |
| ---------- | -- |
| `T? callback` | Callback action that takes an input float value |
| `T? onStart` | Action run before curve evaluation begins |
| `T? onEnd` | Action run after curve evaluation finishes || _returns_ | The generated routine |---
```C#
T? Run(System.Action{System.Single})
```
> Generate a coroutine that can be run on a MonoBehaviour to evaluate a callback with the curve's value over time

| parameters |    |
| ---------- | -- |
| `T? callback` | Callback action that takes an input float value || _returns_ | The generated routine |