# today-performance-optimization

```yaml
skill: performance-optimization
repo: https://github.com/AlibabaDamo888/today-performance-optimization
for: Today (todayai.cn) local skill
category: coding
what: "先测再优化：从前端 Core Web Vitals 到后端查询与数据库，按「测量→找瓶颈→改→再测」的流程走。"
use_when:
  - "页面加载慢、CWV 不达标"
  - "怀疑有 N+1 查询或慢 SQL"
  - "改完性能想确认有没有真变快"
not_for:
  - "没测量就凭感觉重构"
  - "安全或代码风格问题"
triggers:
  - "这个页面好慢"
  - "优化下性能"
  - "N+1 查询怎么查"
  - "LCP 怎么降"
skill_path: ~/.today/skills/user/performance-optimization/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-performance-optimization.git ~/.today/skills/user/performance-optimization
commands:
  - "读 references/upstream-skill.md 的完整流程（addyosmani/agent-skills）"
input: "代码、页面地址或性能数据"
output: "瓶颈定位 + 修改 + 前后对比"
runtime: "纯提示词；可跑命令测量"
upstream: https://github.com/addyosmani/agent-skills
upstream_stars: "127125"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（2026-12-28：127125 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-performance-optimization.git ~/.today/skills/user/performance-optimization
```

给它文件或网址说「哪慢、怎么改」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/optimization-patterns.md
references/upstream-skill.md
references/shared/performance-checklist.md
```

## 致谢

- 上游：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

## 许可证

MIT，见 `LICENSE`。
