# Requirements
1. redis-cli >= 7.0.x (supports resp3)

# How to run
1. under mako/, build the entire project with ```make```
2. execute ```./build/makoCon```
3. connect it via ```redis-cli -p <port> -h <host>``` for testing

# Running benchmark
```bash
cd mako/third-party/makocon/benchmark

# pre-load keys
redis-benchmark -h 127.0.0.1 -p 6380 -t set -n 20000000 -c 128 -P 20000 -d 8 -r 20000000

# get
redis-benchmark -h 127.0.0.1 -p 6380 -t get -n 20000000 -c 128 -P 20000 -d 8 -r 20000000

# put
redis-benchmark -h 127.0.0.1 -p 6380 -t set -n 20000000 -c 128 -P 20000 -d 8 -r 20000000
```


## 1 thread 

## multi-threads supports

## references
1. [Autocxx design doc](https://docs.google.com/document/d/1LToqVQVAr_vjC_Z_VsuTuVpEigEmm_bNmRaqF68rvbY/edit?usp=sharing)