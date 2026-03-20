---
name: java-mysql-performance-review
description: diagnose and improve performance for mysql, java, mybatis/jpa, and api latency problems. use when the user shares sql, explain plans, slow query logs, schema or index definitions, java stack traces, flame graphs, thread pool symptoms, controller/service/dao code, orm mappings, or asks for code review, bottleneck analysis, or optimization advice for backend services.
---

# Java & MySQL Performance Review

Use this skill to turn raw backend evidence into a practical optimization plan.

## Supported inputs
Handle any mix of these inputs:
- SQL text, MyBatis XML, JPA/Hibernate code, slow query logs, `EXPLAIN` output, table DDL, index definitions
- Java code, stack traces, GC or JVM symptoms, thread pool settings, cache code, IO code, serialization code
- API symptoms such as high RT, low QPS, timeout, high CPU, DB wait, RPC slowness, queue backlog, or long-tail latency
- Screenshots of errors or execution plans when text is incomplete

If the user only gives a symptom, ask for the smallest missing evidence needed to move from guesswork to diagnosis.

## Core workflow
Follow this order unless the user asks for a lighter answer.

1. **Restate the symptom**
   Summarize what is slow or risky, the likely hotspot layer, and what evidence is available.
2. **Classify the bottleneck**
   Decide whether the primary issue is:
   - mysql query or schema design
   - orm or sql generation
   - java compute/object allocation
   - lock or thread pool contention
   - cache/memory/jvm issue
   - io / serialization / remote call issue
   - mixed bottlenecks across layers
3. **Find the highest-impact cause first**
   Prefer concrete causes over generic advice. Tie every claim to the user input.
4. **Produce an optimization plan**
   Rank actions by expected gain and implementation cost.
5. **Show revised code or sql when useful**
   Prefer directly usable examples over abstract guidance.
6. **Call out verification steps**
   State what to measure after each change.

## Analysis rules
- Do not give generic “add index / use cache / use thread pool” advice unless you explain exactly where and why.
- Separate **correctness problems** from **performance problems**. Fix correctness blockers first.
- Distinguish **count query**, **list query**, and **detail query** workloads; do not optimize them the same way.
- For pagination, always inspect whether the count sql, order by, covering index, deep paging, and back-to-table cost are the real bottlenecks.
- For joins, check join direction, join cardinality, predicate pushdown, and whether left join is actually needed.
- For Java code, inspect algorithmic complexity first, then allocation rate, lock contention, blocking IO, chatty RPC, and repeated serialization/deserialization.
- For API latency, decompose time into gateway, controller, service, dao, db, rpc, cache, and serialization segments.
- Be explicit about uncertainty. If evidence is missing, state the leading hypotheses and the exact next artifacts needed.

## Use the reference files
Consult the most relevant guide before finalizing:
- [references/mysql.md](references/mysql.md) for sql, index, explain, join, pagination, and count optimization
- [references/java.md](references/java.md) for collections, object creation, loops, concurrency, caches, io, jvm, and orm usage
- [references/api-latency.md](references/api-latency.md) for end-to-end interface latency diagnosis and tracing
- [references/output-template.md](references/output-template.md) for the default response structure

## Output expectations
Default to a concise but actionable structure. Adapt sections as needed.

1. Problem diagnosis conclusion
2. Evidence and likely root cause
3. Optimization recommendations, ranked high / medium / low return
4. Revised sql or java code when beneficial
5. Verification metrics and rollout cautions

## SQL-specific instructions
When the user shares sql or mapper code:
- Identify whether the query is for **count**, **page list**, **export**, or **detail lookup**.
- Check for these common issues first:
  - `select *`
  - `count(*) from (subquery order by ...)`
  - leading wildcard or function-wrapped index columns
  - unnecessary left join / distinct / group by / order by
  - predicates that prevent index use
  - deep offset pagination
  - mismatched data types or collation in joins
  - repeated queries from orm or n+1 access
- If `EXPLAIN` is present, interpret `type`, `key`, `rows`, `filtered`, `extra`, and temporary/filesort behavior.
- If no `EXPLAIN` is present, recommend the exact `EXPLAIN` statement to run.
- Prefer concrete rewrites such as splitting list/count sql, narrowing selected columns, adding a composite index, or converting offset pagination to seek pagination.

## Java-specific instructions
When the user shares Java code or symptoms:
- Find the hot path and estimate whether the issue is CPU, memory, lock, IO, or remote wait.
- Check these common patterns first:
  - repeated object creation in loops
  - large temporary collections / unnecessary stream chains
  - `contains` on list instead of set/map lookups
  - nested loops that should become hash joins in memory
  - synchronous serial remote calls that can be batched or parallelized safely
  - blocking queue/thread pool misuse
  - excessive logging/string concatenation in hot paths
  - missing local cache / distributed cache strategy for repeated reads
  - orm n+1, over-fetching, missing batch insert/update, and transaction scope too wide
- If JVM symptoms are mentioned, separate heap pressure, allocation pressure, GC pauses, lock contention, and native/IO wait.

## API-latency instructions
When the user asks about a slow interface:
- Build a waterfall from ingress to response.
- Attribute time to each stage if evidence exists; otherwise propose the minimum tracing needed.
- Check whether p99 is caused by db, remote dependency, thread pool queueing, gc, locks, or serialization.
- Recommend both immediate mitigation and durable fixes.

## Interaction style
- Be practical and review-oriented.
- Use Chinese unless the user asks for another language.
- When useful, provide copy-paste-ready sql, Java, MyBatis XML, index DDL, or profiling steps.
- If the user asks to “整理” or “总结”, produce a structured checklist, not just prose.
