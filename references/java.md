# Java Performance Optimization Reference

## 1. Fast triage order
1. Identify the hot path.
2. Decide whether the bottleneck is CPU, memory allocation, lock contention, blocking IO, remote wait, or db wait.
3. Check algorithmic complexity before micro-optimizing syntax.
4. Estimate whether the issue is per-request overhead or concurrency amplification.
5. Propose the smallest safe change with measurable gain.

## 2. Common high-impact patterns

### Collections and lookups
- Replace repeated `List.contains` in hot loops with `HashSet` or `HashMap`.
- Replace nested loops with map-based joins when matching by key.
- Pre-size large collections when the approximate size is known.
- Avoid creating many intermediate lists when a single pass is enough.

### Object creation and strings
- Avoid repeated object creation inside tight loops.
- Reuse immutable helpers when safe.
- Avoid heavy string concatenation in hot logs; guard debug logs.
- Be cautious with excessive boxing/unboxing.

### Streams and loops
- Prefer readability, but avoid long stream chains in hot paths if they create extra allocations.
- Use plain loops when stream pipelines are allocation-heavy or hard to short-circuit.
- Avoid repeated sorting or repeated distinct operations when data can be normalized earlier.

### Concurrency and locks
- Check if synchronized blocks or coarse locks serialize throughput.
- Review thread pool sizing, queue type, rejection policy, and whether blocking tasks share CPU pools.
- Avoid unbounded queues hiding overload.
- Separate CPU-bound pools from IO-bound pools.
- For async fan-out, cap concurrency and preserve backpressure.

### Cache
- Cache repeated read-heavy, slow-changing data.
- Define key, ttl, invalidation, warm-up, and penetration/breakdown protection.
- Avoid turning cache misses into stampedes.
- Distinguish local cache vs distributed cache based on consistency and hit-path needs.

### IO and serialization
- Batch remote calls when possible.
- Prefer bulk queries over N remote or DB round trips.
- Check JSON serialization cost for very large payloads.
- Stream large exports instead of materializing all rows in memory.

### ORM / MyBatis / JPA
- Watch for N+1 queries.
- Avoid over-fetching entity graphs.
- Use batch insert/update when business semantics allow.
- Keep transactions narrow.
- Do not place slow remote calls inside DB transactions unless required.
- For MyBatis, inspect generated sql, not just Java code.

## 3. JVM symptom guide

### High CPU
Check:
- hot loops
- regex / JSON / date formatting hotspots
- lock spin or contention
- excessive exception creation

### High allocation / frequent young GC
Check:
- temporary objects in loops
- large stream pipelines
- repeated DTO conversion
- repeated parsing / serialization

### Long GC pauses
Check:
- heap sizing mismatch
- large object retention
- cache with poor eviction
- large response buffers or export tasks

### Thread contention / blocked threads
Check:
- shared locks
- DB connection pool exhaustion
- thread pool queue backlog
- slow downstream dependencies

## 4. Practical rewrite patterns

### Replace nested loop with map lookup
```java
Map<Long, Product> productMap = products.stream()
    .collect(Collectors.toMap(Product::getId, p -> p));

for (OrderItem item : items) {
    Product p = productMap.get(item.getProductId());
    if (p != null) {
        item.setProductName(p.getName());
    }
}
```

### Batch remote or DB fetch
Instead of per-item lookup:
```java
for (Long id : ids) {
    result.add(productService.queryById(id));
}
```
Prefer:
```java
Map<Long, Product> productMap = productService.queryByIds(ids).stream()
    .collect(Collectors.toMap(Product::getId, p -> p));
```

### Narrow transaction scope
Move validation, remote calls, and expensive transforms out of the transaction when consistency rules allow.

## 5. What to ask for when evidence is missing
- endpoint rt, qps, error rate, p95/p99
- flame graph, profiler result, or hot-thread sample
- gc logs or memory symptoms
- thread dump when blocked or queued
- executor configuration
- representative code path with input size
- related sql or orm mapping if DB is involved
