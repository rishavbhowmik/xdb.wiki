Index is basically 

```rs
Vec<Key, Vec<Value>>
```

Tuples for index sync

```js
// INSERT - add value against a key
{ INSERT_ENUM, KEY, VALUE }
// REMOVE - remove a value from a key
{ REMOVE_ENUM, KEY, VALUE }
// DELETE - delete entire key and its values
{ DELETE_ENUM, KEY }
```

