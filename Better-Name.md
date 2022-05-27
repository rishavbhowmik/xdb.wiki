### Folder naming

```

/.github/
  /workflows/      <- All CI scripts here

/util/             <- All reusable utility functions and enums
  /src/
    /error.rs
    /byte_cursor.rs

/fspagestore/      <- Page storage logic on FS
  /src/
    /page.rs       <- Renaming block to page
    /lib.rs        <- Storage logic
 
/pagelist/         <- rename `logchain` to page list, as we rename blocks to page

/index/            <- Indexing logic

```