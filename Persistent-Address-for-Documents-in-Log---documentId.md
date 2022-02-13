## `documentId`

Each document in a storage can be linearly assigned a unique nonNegative integer. This is a permanent Id for a document, even when the document is deleted.

Each documentId is mapped against head segment's blockIndex of a document's log.

## Why do we need `documentId`?

The head segment's blockIndex of a document's log, can change, as the document is updated or the storage is rebased. Thus `documentId` will provide a permanent address to locate any document.

The items of Index Tables will store `documentId` of their respective documents.

## DocumentId map

Array of blockIndexes, where index of the item is the document Id.

```
{documentId}   {headSegmentBlockIndex}
   ⬇️                     ⬇️ 
---------|----------------------------------|
    0    | document0's blockIndex <4 Bytes> |
---------|----------------------------------|
    1    | document1's blockIndex <4 Bytes> |
---------|----------------------------------|
    2    | document2's blockIndex <4 Bytes> |
---------|----------------------------------|
    3    | document3's blockIndex <4 Bytes> |
---------|----------------------------------|
```

This map will be stored and read from documentIdMap's log in storage.

> In simple words, we store the blockIndex of every new document log's head segment in a collection.
> 
> Since size_of(BlockIndex) is known, the time complexity is `O(1)*timeForHardDiskToSeek`
