# Requirements
1. redis-cli >= 7.0.x (supports resp3)

# How to run
1. under mako/, build the entire project with ```make```
2. execute ```./build/makoCon```
3. connect it via ```redis-cli -p <port> -h <host>``` or a benchmark

# Running benchmark
1. Ensure Redis version is above 7.0 (so RESP3 is fully supported)
2. under mako/thire-party/makocon/benchmark
3. execute ```redis-bench.sh``` or ```redis-bench-pipeline.sh```, following prompt hints
4. examine the result

## 1 thread 

## multi-threads supports

## references
1. [Autocxx design doc](https://docs.google.com/document/d/1LToqVQVAr_vjC_Z_VsuTuVpEigEmm_bNmRaqF68rvbY/edit?usp=sharing)