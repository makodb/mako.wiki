## Goal

Make mako practical, and others can use it

### 1. Add Redis client

We want to provide a Redis compatible API to users, so many users can use MakoDb easily, without changing their codebases. 

**Status**: We can use Redis client to issue a simple GET/PUT to MakoDb

**Working on**: 
1. Work on (Evaluate the throughput of simple PUT/GET (not transactions) to get some baselines
2. Integrate in into Mako with transactions, and more operations supports.

### 2. Decouple mako codebase as a library



2. Decouple mako codebase, users can use mako as a libaray like rocksdb
3. Program would be robust and run for a long time, no crash, no memory leak etc
4. Persist data into disk
5. Replication layer uses Raft
6. We want to support more flexible sharding policy
7. Replace erpc (dpdk framework) with our rrr rpc framework

### Minimal requirements
1. If a shard fails, it can restart and come back