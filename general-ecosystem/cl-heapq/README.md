# cl-heapq: Pure Cluster Priority Queue & Binary Heap

> **Author**: zk-mohammad <ZaidKhan-alamgir@proton.me>  
> **License**: CCFL v2.0  
> **Repository**: `modules/cl-heapq`  

A 100% pure Cluster implementation of the binary heap and priority queue algorithms (equivalent to Python's `heapq` and C++'s `std::priority_queue`).

Zero `cpp_inject`, zero `extern "C"`, zero external dependencies.

## Features
- **Min-Heap & Max-Heap**: First-class support for both min-oriented and max-oriented priority queues.
- **Logarithmic Operations**: `heappush` and `heappop` execute in strictly $O(\log n)$ time.
- **Linear-Time Floyd Heapify**: `heapify` transforms an arbitrary vector into a valid heap in $O(n)$ time.
- **Combined Operations**: `heap_pushpop` and `heap_replace` for high-throughput streaming workloads.
- **Top-K Selectors**: `heap_nsmallest` and `heap_nlargest`.

## Quickstart

```cluster
import "cl-heapq/heapq.zk"

fn main():
    h := heap_min()
    heappush(h, 42)
    heappush(h, 10)
    heappush(h, 99)

    smallest := heappop(h) // 10
    print("Smallest: " + to_text(smallest))
```
