### Index is basically

```rs
Vec<Key, Vec<Value>>
```

### Tuples for index sync

```js
// INSERT - add value against a key
{ INSERT_ENUM, KEY, VALUE }
// REMOVE - remove a value from a key
{ REMOVE_ENUM, KEY, VALUE }
// DELETE - delete entire key and its values
{ DELETE_ENUM, KEY }
```

### Index in storage

For a storage which supports indexes, we first create a main-index, persisted in main-index-log with known head block (possibly block index 0).

main-index-log stores the data of all the index logs present in storage including itself.