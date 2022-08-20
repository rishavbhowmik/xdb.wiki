In a database it's more efficient store data of a specific size/type in PageStore of page_size specific to them.

Normally where we can put multiple files for separate PagePage store, archiving efficient storage is not a hassle at all if using SSD.

However when our DBMS is a `*lite`(for local storage), we need to store everything in a single file. And with an HardDisk we need a common pipeline to ensure consistent and optimised accessed to the disk.

That's were Idea of additional layer of PageStore with smaller page_len comes in.