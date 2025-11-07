## Goal

Make mako practical, and others can use it

### Add Redis client

We want to provide a Redis compatible API to users, so many users can use MakoDb easily, without changing their codebases. 

**Status**: We can use Redis client to issue a simple GET/PUT to MakoDb

**TODO**: 
1. Work on (Evaluate the throughput of simple PUT/GET (not transactions) to get some baselines
2. Integrate in into Mako with transactions, and more operations supports.

### Refactor Mako
[x] Compile Mako as a third-party library `libmako` as rocksdb
[x] Add a socket transport layer in erpc (DPDK) framework, so that users don't need to rely on DPDK or RDMA
[ ] Make it robust and run for a long time: no crash, no memory leak
[ ] Add more test cases
[ ] Replace erpc (DPDK) with rrr framework

### Dynamic sharding

We want to user to specify how to shard database.

**Status**: Currently, we have to specify number of shards and how to shard keys (hardcoded hash function) in the beginning.

**TODO**:
1. let users to specify sharding policy


### Perist data into disk
We want to persist data into disk, and consider main memory cannot hold all dataset

**Status**: All in-memory are persisted into rocksdb in disk and use the watermark to control client visibility; but all data are still in memory.

**TODO**:
1. test on more large disk perist to saturate the disk bandwidth
2. design how to only read from both disk and in-memory
3. we should support reload entire database from disk


### Replication layer uses Raft

We have janus framework that supports Paxos and Raft, and evolves a lot; while Mako's paxos implementation are very old.

**Working**: Krish is working on merging our latest Janus framework into Mako
