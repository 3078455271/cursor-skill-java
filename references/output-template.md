# Default Output Template

Use this as the default structure and adapt when the user asks for a lighter or heavier report.

## 1. 问题诊断结论
- 一句话说明最可能的主瓶颈
- 说明是 correctness blocker、单点性能问题，还是链路混合问题

## 2. 证据与原因判断
- 列出直接证据
- 如果证据不足，列出 2-3 个最可能假设和所需补充材料

## 3. 优化建议清单
按收益排序输出：

### 高收益
- 建议
- 原因
- 风险/注意点

### 中收益
- 建议
- 原因
- 风险/注意点

### 低收益
- 建议
- 原因
- 风险/注意点

## 4. 可落地修改示例
- SQL 重写 / 索引 DDL / MyBatis XML / Java 代码片段

## 5. 验证方式
- 建议对比的指标：RT、QPS、rows examined、扫描行数、GC 次数、线程池队列长度、错误率等
- 建议灰度或回滚注意点
