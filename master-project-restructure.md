# master-project-restructure-pagestore

## Storage -> PageStore

- `segment` -> `page`
- Storage header was 32bit Uint segment len -> PageStore header is 64bit Uint page len
- Method `write_block(page_index: usize, page_data: &[u8])` -> Method `write_page(page_index: usize, page_data: &[u8], force_payload_size_0: bool)`
> force_payload_size_0 is required for delete method, to set payload size as 0 in case of hard delete, while overwrite all bytes with 0s

### New integrated tests

- Keep existing storage flows tests.
- Add tests for individual methods.
- Keep test data in .rs files, with nice elaboration of each byte