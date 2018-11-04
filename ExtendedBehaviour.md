# `UModules::Basic` ExtendedBehaviour

### Basic usability extensions to MonoBehaviour

## Fields
`private Transform `**`_transform`**
- _Cached Transform component, if it has been gotten yet_

`new public Transform `**`transform`**
- _Redefined transform property to get Transform component on first reference, then return cached value_


## Methods
`public virtual void `**`Initialize`**`()`
- _Child classes can implement initialization here_

`protected void `**`Awake`**`()`
- _Call Initialize on Awake_

`public void `**`Printf`**`(...)`
- _Debug log function that automatically formats output. Adds class name to start of message, and caller name on second line_
- `string `**`format`** : _Message string, including format placeholders `{0}`, `{1}`, etc._
- `params object[] `**`args`** : _Objects that get passed to `string.Format`_