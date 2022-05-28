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

### Story of Logchain

In storage file we map the file in blocks of fixed sizes, where each block has an index number.
Now a list of these blocks, is what we need for storing logs(data which can be appended).
Now a quick name for this could be `blockchain`!!! W*f
So lets call it log chain... I am going crazy

I finally got a sensible name pagelist. I hope it's sensible if I name blocks as pages (which is more correct speaking of other storage engines such as sqlite) 