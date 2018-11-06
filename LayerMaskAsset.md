# [UModules::`Basic`](Home) LayerMaskAsset
_UModules.LayerMaskAsset_
> Reusable asset to hold a static layer mask.
Many behaviors can share a reference to this mask, thus it can be changed in just one location to affect anything referencing it.

## Fields
```C#
T? value
```
> The stored layer mask

## Methods
```C#
T? Test(System.Int32)
```
> Test if a given layer is contained within the mask

| parameters |    |
| ---------- | -- |
| `T? layer` | The subject layer || _returns_ | True if the layer is contained in the mask, false otherwise |---
```C#
T? op_Implicit(UModules.LayerMaskAsset)~UnityEngine.LayerMask
```
> Implicitly convert a LayerMaskAsset to a LayerMask

| parameters |    |
| ---------- | -- |
| `T? layerMaskAsset` |  |