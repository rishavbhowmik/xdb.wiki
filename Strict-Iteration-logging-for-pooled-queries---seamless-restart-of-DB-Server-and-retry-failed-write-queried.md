### Query Iteration log

- store records of TODO write operation
- store records of Completed write operations
- cleared every time server's retries are complete on restart.

It can be used while server restart

### How a single write query will be processed

1. LockDocument being accessed by queries
2. Update Indexes
3. Prepare Document update queue
4. Log Document update queue operations in Query Iteration log
5. Set Document logs and update compete on Query Iteration log
6. Unlock Documents