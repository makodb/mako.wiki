# Requirements
1. redis-cli >= 7.0.x (supports resp3)
2. https://github.com/Jiyang-Wu/MakoCon, branch: master
3. https://github.com/makodb/mako, branch: mako-dev

# How to start Mako application
```bash
# under mako main project

make -j$(nproc)

# Main entrance in C++
./build/makoCon

# Testing connection
redis-cli -h 127.0.0.1 -p 6380
```

# Flow
```
══════════════════════════════════════════════════════════════════════════════
                              INITIALIZATION PHASE
══════════════════════════════════════════════════════════════════════════════

C++ main()
    │
    ├── Setup database, RustWrapper, tables
    │
    └── rust_init(n_threads)
            │
            └── for thread_id in 0..n_threads:
                    │
                    └── std::thread::spawn()
                            │
                            ├── Create SO_REUSEPORT socket (BLOCKING mode)
                            │   (dedicated kernel accept queue)
                            │
                            ├── cpp_worker_thread_init(thread_id) ──────► C++
                            │       │
                            │       └── ensure_thread_info()
                            │               ├── mbta_type::thread_init()
                            │               ├── allocate tl_arena
                            │               └── setup thread-local buffers
                            │
                            ├── barrier.wait() (sync all threads)
                            │
                            └── Enter Accept Loop...

══════════════════════════════════════════════════════════════════════════════
                              REQUEST PHASE (per connection)
══════════════════════════════════════════════════════════════════════════════

Redis Client (redis-benchmark, redis-cli, etc.)
    │
    │  TCP connection to 127.0.0.1:6380
    ▼
Kernel (SO_REUSEPORT load balancing)
    │
    │  Distributes to one of N sockets
    ▼
Rust Worker Thread (e.g., thread-3)
    │
    ├── listener.accept()  ← BLOCKS until connection arrives
    │
    └── handle_client_sync(stream)  ← BLOCKS until client done
            │
            ├── stream.read()  ← BLOCKS until data arrives
            │
            ├── Parse RESP3 frame (GET key / SET key value)
            │
            ├── cpp_execute_request_sync(op, key, val) ──────► C++
            │       │                                    BLOCKS
            │       └── RustWrapper::execute_request()
            │               │
            │               ├── ensure_thread_info() (already done)
            │               │
            │               ├── db->new_txn()
            │               │
            │               ├── customerTable->get() or ->put()
            │               │
            │               ├── db->commit_txn()
            │               │
            │               └── return result ◄────────────────── C++
            │
            ├── Write RESP3 response to buffer
            │
            ├── writer.flush()  ← BLOCKS until sent
            │
            └── Loop for next command (pipelining supported)
```

### Thread Independence
The tokio worker threads are supposed to initize thread context, but no `scoped_db_thread_ctx ctx(db, false);`. It can work probably without multi-threads.

Each thread operates **completely independently** - no coordination during request processing:

```
Thread 0                    Thread 1                    Thread 2
    │                           │                           │
    ▼                           ▼                           ▼
accept() ←── Client A      accept() ←── Client B      accept() ←── Client C
    │                           │                           │
    ▼                           ▼                           ▼
handle_client_sync()       handle_client_sync()       handle_client_sync()
    │                           │                           │
    ▼                           ▼                           ▼
cpp_execute_request()      cpp_execute_request()      cpp_execute_request()
    │                           │                           │
    ▼                           ▼                           ▼
(uses tl_arena_0)          (uses tl_arena_1)          (uses tl_arena_2)

     ↑                          ↑                          ↑
     └── COMPLETELY INDEPENDENT ─┴── NO SHARED STATE ──────┘
```


```bash
PORT=6380
tol_requests=2000000 # Total number of requests (default 100000)
clients=128 # Number of parallel connections (default 50)
pipenum=2000 # Pipeline <numreq> requests. Default 1 (no pipeline). 
# If pipenum is 20000, it would throw an error: `Client handling error: Connection reset by peer (os error 104)`

# -d: Data size of SET/GET value in bytes (default 3)
# -r <keyspacelen>: Use random keys for SET/GET/INCR
# -t <tests>: Only run the comma separated list of tests.


# put
redis-benchmark -h 127.0.0.1 -p $PORT -t set -n $tol_requests -c $clients -P $pipenum -d 8 -r 20000000

# get
redis-benchmark -h 127.0.0.1 -p $PORT -t get -n $tol_requests -c $clients -P $pipenum -d 8 -r 20000000
```


## references
1. [Autocxx design doc](https://docs.google.com/document/d/1LToqVQVAr_vjC_Z_VsuTuVpEigEmm_bNmRaqF68rvbY/edit?usp=sharing)