# Requirements
1. redis-cli >= 7.0.x (supports resp3)

# How to run
1. under mako/, build the entire project with ```make```
2. execute ```./build/makoCon```
3. connect it via ```redis-cli -p <port> -h <host>``` or a benchmark

# Running benchmark
1. under mako/third-party/makocon/benchmark
2. execute ```redis-bench.sh``` or ```redis-bench-pipeline.sh```, following prompt hints (bash redis-bench-pipeline.sh 6380 -p)
3. examine the result

## 1 thread 

## multi-threads supports

## references
1. [Autocxx design doc](https://docs.google.com/document/d/1LToqVQVAr_vjC_Z_VsuTuVpEigEmm_bNmRaqF68rvbY/edit?usp=sharing)