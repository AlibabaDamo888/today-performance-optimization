---
name: performance-optimization
description: "先测再优化：从前端 Core Web Vitals 到后端查询与数据库，按「测量→找瓶颈→改→再测」的流程走。用户说「这个页面好慢」时用。"
metadata:
  version: "today.1"
  today:
    category: coding
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# performance-optimization（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：页面加载慢、CWV 不达标
- **用**：怀疑有 N+1 查询或慢 SQL
- **用**：改完性能想确认有没有真变快
- **不用**：没测量就凭感觉重构
- **不用**：安全或代码风格问题

## 怎么做

1. 定目标：哪个指标、现在多少、要到多少。
2. 测量：拿真实数据（Lighthouse、耗时日志、EXPLAIN）。
3. 找瓶颈：只改测出来的那一处；前端看图片/字体/JS，后端看查询与缓存。
4. 再测一遍对比前后，写清改了什么、收益多少。

## 规则

- 没有测量数据不开始改。
- 一次只改一处，便于归因。
- 没实测的数字标「未验证」。
