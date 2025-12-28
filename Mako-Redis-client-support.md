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

# Current implementation
```
--> ./examples/makoCon.cc

--> ./rust-lib/src/lib.rs

 
  Main (C++) --|
               |
             rust_init
               |
               |----------------->  Multiple threads on port 6380 with tokio (Rust)
                                                  |
                                                  |
                                  Each thread receives requests, and call C++
                                                  |
                                                  | 
 execute_request <---cpp_execute_request_sync-----|

```
The tokio worker threads are supposed to initize thread context, but no `scoped_db_thread_ctx ctx(db, false);`. It can work probably without multi-threads.


# Running benchmark
- [ ] clients close inappropriately
- [ ] `--threads n`: enable multi-threads
- [ ] multi-threads in Mako? 
- [ ] we probably still need to use autocxx for future maintenance

```bash
PORT=6380
tol_requests=20000000 # Total number of requests (default 100000)
clients=128 # Number of parallel connections (default 50)
pipenum=5000 # Pipeline <numreq> requests. Default 1 (no pipeline). 
# If pipenum is 20000, it would throw an error: `Client handling error: Connection reset by peer (os error 104)`

# -d: Data size of SET/GET value in bytes (default 3)
# -r <keyspacelen>: Use random keys for SET/GET/INCR
# -t <tests>: Only run the comma separated list of tests.


# pre-load keys
redis-benchmark -h 127.0.0.1 -p $PORT -t set -n $tol_requests -c $clients -P $pipenum -d 8 -r 20000000

# get
redis-benchmark -h 127.0.0.1 -p $PORT -t get -n $tol_requests -c $clients -P $pipenum -d 8 -r 20000000

# put
redis-benchmark -h 127.0.0.1 -p $PORT -t set -n $tol_requests -c $clients -P $pipenum -d 8 -r 20000000
```


## references
1. [Autocxx design doc](https://docs.google.com/document/d/1LToqVQVAr_vjC_Z_VsuTuVpEigEmm_bNmRaqF68rvbY/edit?usp=sharing)