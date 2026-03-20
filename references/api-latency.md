# API Latency Diagnosis Reference

## 1. Build the waterfall
Break end-to-end latency into:
1. gateway / ingress
2. authentication / routing / filters
3. controller
4. service logic
5. cache
6. db / orm
7. rpc / http / mq dependencies
8. serialization / compression
9. response write-back

## 2. Triage questions
- Is the issue average latency or p99 tail latency?
- Is it load-related or always slow?
- Did errors, retries, or timeouts increase?
- Is one dependency dominating time?
- Is the app CPU-bound, db-bound, or waiting on downstream services?

## 3. Common causes by symptom
### High average RT
- expensive SQL or missing indexes
- over-fetching or heavy object mapping
- large response serialization
- unnecessary synchronous calls

### High p99 RT
- db lock waits
- thread pool queueing
- GC pauses
- slow downstream or retry storms
- cache breakdown or cold misses

### Throughput collapse
- connection pool exhaustion
- lock contention
- unbounded queue growth
- downstream dependency saturation

## 4. Minimum evidence to request
- p50 / p95 / p99 latency
- per-layer tracing spans
- DB slow logs or top SQL
- thread pool active/queue/rejection stats
- CPU and GC metrics
- downstream timeout and retry configuration

## 5. Recommended response shape
- diagnosis conclusion
- likely bottleneck stage
- immediate mitigation
- durable fix
- validation plan with metrics
