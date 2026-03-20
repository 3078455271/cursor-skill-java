# MySQL Optimization Reference

## 1. Fast triage order
1. Confirm whether the sql is **failing** or just **slow**.
2. Determine query type: count / page list / detail / aggregation / export.
3. Review where clause, join conditions, selected columns, order by, group by.
4. Review `EXPLAIN`.
5. Review table size, cardinality, and index definitions.
6. Decide whether the problem is sql shape, missing index, poor index order, excessive rows scanned, or bad pagination pattern.

## 2. High-value red flags
- `select *` on large tables
- `count(*)` wrapping a heavy subquery
- `order by` inside count subquery
- `left join` used when `inner join` is semantically enough
- filtering after joining instead of before joining
- functions on indexed columns, e.g. `date(create_time)`
- implicit type conversion, e.g. varchar join to bigint
- `like '%keyword'`
- `or` conditions that break index usage without rewrite
- `limit 100000, 20`
- `group by` / `distinct` used to fix duplicate rows caused by poor joins

## 3. Count query rules
- Count sql should be simpler than list sql.
- Remove `order by` from count queries.
- Avoid `count(*) from (select ... join ... order by ...) t` unless required by correctness.
- If the count does not depend on joined table filters, count only the primary table.
- If joins are needed for correctness, count the smallest stable key, e.g. `count(1)` or `count(distinct s.id)` depending on duplication risk.

## 4. Pagination rules
### Offset pagination
Use only for shallow pages.
- Need index support for where + order by.
- Avoid selecting wide rows before limit.
- Consider first querying ids, then fetching details.

### Seek pagination
Prefer for deep pages.
```sql
where id < ?
order by id desc
limit ?
```
Use a stable ordered key, often `(create_time, id)` or `id`.

## 5. Composite index heuristics
Design indexes from actual predicates.
- Equality columns first
- Range columns next
- Order by columns after filtering columns when it helps avoid filesort
- Keep the index narrow and selective
- Consider covering index only when it materially reduces back-to-table cost

Examples:
- `where del_flag = 0 and warehouse_id = ? order by id desc`
  -> `(del_flag, warehouse_id, id)`
- `where tenant_id = ? and status = ? and create_time >= ?`
  -> `(tenant_id, status, create_time)`

## 6. EXPLAIN interpretation checklist
Focus on:
- `type`: prefer `const`, `ref`, `range`; beware `ALL`
- `key`: which index is chosen
- `rows`: estimated scanned rows
- `filtered`: selectivity hint
- `extra`:
  - `Using where` is common
  - `Using index` can indicate covering read
  - `Using temporary` is a warning for grouping/sorting
  - `Using filesort` means sort not satisfied by index

## 7. Join optimization checklist
- Verify join keys are indexed on the driven side.
- Check whether join columns have the same type and collation.
- Push filters to the earliest possible table.
- Replace unnecessary left join with inner join.
- Avoid joining large tables before applying selective predicates.
- If one-to-many join explodes row count, consider pre-aggregation or semi-join patterns.

## 8. Rewrite patterns
### Split count and list
```sql
-- count
select count(1)
from erp_inventory_stock s
where s.del_flag = 0;

-- list
select s.id, s.product_id, s.warehouse_id, w.name
from erp_inventory_stock s
left join erp_warehouse w on w.id = s.warehouse_id and w.del_flag = 0
where s.del_flag = 0
order by s.id desc
limit ?, ?;
```

### Narrow columns
Replace `select s.*` with only required fields.

### Convert offset to seek
```sql
select id, name
from t
where tenant_id = ? and id < ?
order by id desc
limit 20;
```

## 9. What to ask for when evidence is missing
- `show create table ...`
- existing indexes
- exact sql with bind values or representative values
- `EXPLAIN` or `EXPLAIN ANALYZE`
- row counts and approximate data distribution
- whether slow path is list page, count, export, or detail lookup
