## Goal

1. Redis client
2. Decouple mako codebase, users can use mako as a libaray like rocksdb
3. Program would be robust and run for a long time, no crash, no memory leak etc
4. Persist data into disk
5. Replication layer uses Raft
6. We want to support more flexible sharding policy
7. Replace erpc (dpdk framework) with our rrr rpc framework

### Minimal requirements
1. If a shard fails, it can restart and come back