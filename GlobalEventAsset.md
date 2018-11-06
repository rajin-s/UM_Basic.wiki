# [`UModules::Basic`](Home) GlobalEventAsset
_UModules.GlobalEventAsset_
> A reusable asset representing a single communication channel.
Behaviours can subscribe to a global event with some callback, or notify all subscribers to execute those callbacks.

## Fields
```C#
T? sendWithObject
```
> Callbacks to execute that take an input parameter

---
```C#
T? sendWithoutObject
```
> Callbacks to execute that don't take any input parameters

## Methods
```C#
T? Subscribe(System.Action{System.Object})
```
> Subscribe to the event with a callback that takes an input parameter

| parameters |    |
| ---------- | -- |
| `T? receiverCallback` | The method to be executed when the event is sent |---
```C#
T? Unsubscribe(System.Action{System.Object})
```
> Unsubscribe a callback that takes an input parameter from the event

| parameters |    |
| ---------- | -- |
| `T? receiverCallback` | The method to no longer be executed when the event is sent |---
```C#
T? Subscribe(System.Action)
```
> Subscribe to the event with a callback that doesn't take an input parameter

| parameters |    |
| ---------- | -- |
| `T? receiverCallback` | The method to be executed when the event is sent |---
```C#
T? Unsubscribe(System.Action)
```
> Unsubscribe a callback that doesn't take an input parameter from the event

| parameters |    |
| ---------- | -- |
| `T? receiverCallback` | The method to no longer be executed when the event is sent |---
```C#
T? Send(System.Object)
```
> Send the event to execute registered callbacks

| parameters |    |
| ---------- | -- |
| `T? content` | Optional input parameter to send to subscribers that expect some input |