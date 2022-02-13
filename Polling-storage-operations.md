Version 1 focuses of preparing an understandable code base and only 1 query at a time.

However for pooled queries which may require simultaneous operations with logs, we need a mechanism to collect operations in memory, sort them and then perform them serially. Thus make the flow very efficient for HardDisks.

Further more the inMemory queue of operations on storage can be updated while the operations are being executed on storage. This will make log traversal faster.

Polling is meant to reduce the halting(stops spinning) of disk while queries are in progress.

_We can consider this when we have plenty of unit test, integration test and benchmarking from Version 1, and analysis of benchmarks on actual hardware_