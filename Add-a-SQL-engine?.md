Mako is a replicated and multi-shard K-V store, with Get/Put/Delete interfaces in transactions. Is it possible to add a SQL engine on top of it? This is similar to TiDB/TiKV where compute and storage layer are decoupled.

### Add a SQL layer (Serverless)
The purposes of this layer are:
- Accept SQL queries
- Parse, optimize, and execute queries
- Coordinate distributed transactions
- **Route tasks to appropriate shards**

Luckily, there are several open-sourced SQL parsers we can use.

### Add a metadata service
- Store schema metadata (tables, columns, indexes)
- Manage table/shard mapping (which data is on which shard)
- Provide distributed transaction IDs (monotonically increasing timestamps)
- Monitor cluster health and perform load balancing

Probably use etcd or zookeeper

### Implement Executors
- Aggratation 
- IndexScan
- TableScan
- Section
- TopN

## Orchestrate the K-V store format
We can use Mako to store data and index. For data, format can be similar to `t{tableID}_r{rowID}`; for index, format can be similar to `t{tableID}_i{indexID}_{encode(column-1)}_{encode(column-2)}`