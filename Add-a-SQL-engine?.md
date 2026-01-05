Mako is a replicated and multi-shard K-V store, with Get/Put/Delete interfaces in transactions. Is it possible to add a SQL engine on top of it? This is similar to TiDB/TiKV where compute and storage layer are decoupled.

### Add a SQL layer (Serverless)
The purposes of this layer are:
- Accept SQL queries
- Parse to AST, optimize into plans, and execute queries
- Coordinate distributed transactions
- **Route tasks to appropriate shards**

Luckily, there are several open-sourced SQL parsers we can use. 

### Add a metadata service
- Store schema metadata (tables, columns, indexes)
- Manage table/shard mapping (which data is on which shard)
- Provide distributed transaction IDs (monotonically increasing timestamps)
- Monitor cluster health and perform load balancing

Probably use etcd or zookeeper

### Implement Executors (Core parts)
- Aggratation 
- IndexScan
- TableScan
- Section
- TopN

The strategy is to use pull-base solution,
- SQL layer fetches data from K-V store
- Performs joins, aggregations, filtering in SQL layer

## Orchestrate the K-V store format
We can use Mako to store data and index. 

Encode each SQL table row as a K-V pair:

```
Key Format:
  t{TableID}_r{RowID}
  
Value Format:
  [col1_value, col2_value, col3_value, ...]
  
Example:
  Key:   t100_r42
  Value: "\x01\x00\x05Alice\x02\x00\x04\x00\x00\x00\x1E"
         (user_id=1, name="Alice", age=30, encoded)
```

Encode secondary index,
```
Unique Index:
  Key:   t{TableID}_i{IndexID}_{IndexedColumnValue}
  Value: {RowID}
  
Non-Unique Index:
  Key:   t{TableID}_i{IndexID}_{IndexedColumnValue}_{RowID}
  Value: NULL or empty (key existence is sufficient)

Example (index on "name"):
  Key:   t100_i1_Alice_42
  Value: (empty)
```