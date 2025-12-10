Based on commit: f89c99bcc421ad29c6cfe7b72d58d507d1d669f8

## Install on Windows

Platform: 
  - wsl (we don't use docker as wsl is more convenient)
  - windows 10
  - wsl limit: 16GB RAM, 8 CPUs (you can config via .wslconfig)

### Test cases
| Command                           | Status / Notes                                                                                         |
|-----------------------------------|----------------------------------------------------------------------------------------------------------|
| `./ci/ci.sh rrrTests`             | **test_rpc_extended  hangs rarely** → `handle_read` returns too early (fix: feb79a1) but still rarely hangs; 0/50 hangs locally  |
| `./ci/ci.sh simpleTransaction`    | OK                                                                                                       |
| `./ci/ci.sh simplePaxos`          | OK                                                                                                       |
| `./ci/ci.sh shardNoReplication`   | NOT OK, **Killed**, and not rare                                                                                |
| `./ci/ci.sh shardNoReplicationErpc` | NOT OK, **Consumes too much CPU**                                                                             |
| `./ci/ci.sh shard1Replication`    | NOT OK,  **Consumes too much RAM**                                                                               |
| `./ci/ci.sh shard2Replication`    | NOT OK,  **Consumes too much RAM**                                                                               |
| `./ci/ci.sh shard2ReplicationErpc`| NOT OK,  **Consumes too much RAM & CPU**                                                                   |
| `./ci/ci.sh shard1ReplicationSimple` | OK                                                                                                   |
| `./ci/ci.sh shard2ReplicationSimple` | OK                                                                                                   |
| `./ci/ci.sh rocksdbTests`         | OK                                                                                                       |


## Install on Macbook (arm chip)
See https://github.com/makodb/mako/wiki/Run-Mako-on-Mackbook-Pro

### Test cases
| Command                           | Status / Notes                                                                                         |
|-----------------------------------|----------------------------------------------------------------------------------------------------------|
| `./ci/ci.sh rrrTests`             | **test_transport_integration failed**: the cpu is too weak and too slow, the throughput can't reach the minimal requirement: it's not reliable to compute powerfulness of a server to dynamically change the threshold |
| `./ci/ci.sh simpleTransaction`    |         OK            |
| `./ci/ci.sh simplePaxos`          |              OK                                                                                        |
| `./ci/ci.sh shardNoReplication`   |     NOT OK, **Killed**, and not rare             |
| `./ci/ci.sh shardNoReplicationErpc` |                        NOT OK                       |
| `./ci/ci.sh shard1Replication`    |                     NOT OK                                                    |
| `./ci/ci.sh shard2Replication`    |                      NOT OK                                                      |
| `./ci/ci.sh shard2ReplicationErpc`|                       NOT OK                                             |
| `./ci/ci.sh shard1ReplicationSimple` |                     OK                                                                  |
| `./ci/ci.sh shard2ReplicationSimple` |                          OK                                                             |
| `./ci/ci.sh rocksdbTests`         |                                       OK                                                          |

