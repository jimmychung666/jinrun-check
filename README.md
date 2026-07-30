# jinrun-check · Skill 综合评估流水线

> 判资格 → 画边界 → 算价值 → 出档案

## 是什么

**jinrun** 是一套 AI Skill 质量评估工具链，由 4 个 skill 组成三级评估流水线：

```
输入目标 Skill
   │
   ▼
┌──────────────────┐
│ ① jinrun-panduan  │  判资格：这是 Skill 吗？
│   3 维资格判定      │  场景 + 输入 + 结果
│   ~3 分钟          │  🔴 不合格 → 终止
└────────┬─────────┘
         ▼
┌──────────────────┐
│ ② jinrun-bianjie  │  画边界：边界在哪？
│   7 维边界审计      │  用户/场景/输入/输出/权限/知识/失败
│   ~5 分钟          │  输出边界地图 + 漏洞清单
└────────┬─────────┘
         ▼
┌──────────────────────┐
│ ③ jinrun-shiyongcheck │  算价值：值得做吗？
│   9 维实用度评分        │  痛点/频率/输入可得性/输出可执行性/...
│   ~4 分钟              │  满分 100，80+ 建议产品化
└────────┬─────────────┘
         ▼
┌──────────────────┐
│ ④ jinrun-check    │  综合报告：14 节统一档案
│   编排层           │  + 产品化路径（≥80 分）
│   ~12 分钟         │  + 创意点 + 优化路径
└──────────────────┘
```

## 四个 Skill

| Skill | 目录 | 角色 | 维度 |
|-------|------|------|:--:|
| **jinrun-panduan** | `skills/jinrun-panduan/` | 资格判定 | 3 |
| **jinrun-bianjie** | `skills/jinrun-bianjie/` | 边界审计 | 7 |
| **jinrun-shiyongcheck** | `skills/jinrun-shiyongcheck/` | 实用度评分 | 9 |
| **jinrun-check** | `skills/jinrun-check/` | 编排+综合报告 | 14 节 |

## 快速开始

### 安装

将 `skills/` 目录下的 4 个 skill 文件夹复制到你的 Agent 的 skills 目录：

**Claude Code**：
```bash
cp -r skills/jinrun-* ~/.claude/skills/
```

**Cursor**：
```bash
cp -r skills/jinrun-* ~/.cursor/skills/
```

或使用 [Skills Hub](https://github.com/liuxingqitd/skills-hub) 一键安装。

### 使用

**单步评估**（分别使用）：
```
判断这个 skill：E:\AGI\skills\teach-mat
审阅这个 skill 的边界
这个 skill 的实用性怎么样
```

**综合评估**（一键全流程）：
```
综合评估 E:\AGI\skills\teach-mat
```

## 评分体系速览

### panduan 三维资格判定
| 维度 | 权重 | 检验 |
|------|:--:|------|
| 明确场景 | 35% | 触发条件是否具体可操作 |
| 明确输入 | 30% | 输入类型、格式、约束是否清楚 |
| 明确结果 | 35% | 输出是否可预期、可验证 |

### bianjie 七边界审计
| 边界 | 检验 |
|------|------|
| ① 用户边界 | 到底给谁用 |
| ② 场景边界 | 什么时候调用 / 什么时候不能调用 |
| ③ 输入边界 | 需要什么资料，缺了什么不能做 |
| ④ 输出边界 | 交付什么，必须可检查 |
| ⑤ 权限边界 | AUTO 自动执行 / CONFIRM 人工确认 / BLOCK 禁止执行 |
| ⑥ 知识边界 | 知道什么、不知道什么 |
| ⑦ 失败边界 | 8 种失败场景 × 5 要素失败输出 |

### shiyongcheck 九维实用度评分
| 维度 | 权重 | 维度 | 权重 |
|------|:--:|------|:--:|
| 痛点强度 | 15 | 节省价值 | 10 |
| 使用频率 | 10 | 稳定性 | 10 |
| 输入可得性 | 10 | 接入难度 | 5 |
| 输出可执行性 | 15 | 风险可控性 | 10 |
| 结果可验证性 | 15 | | |

**总分判定**：🏆 80-100 高价值 / 👍 65-79 可做 MVP / 🤝 50-64 辅助 Skill / 🛑 <50 不建议

## 已评估的 Skill 案例

| Skill | panduan | bianjie | shiyongcheck | 综合 |
|-------|:--:|:--:|:--:|:--:|
| [teach-mat](https://github.com/liuxingqitd/skills-hub) (教学资料检索) | 9.0 | 6/7 🟢 | 93.0 🏆 | 教科书级别 |
| [shuangwen-diary](https://github.com/) (番茄爽文创作) | 9.5 | 6/7 🟢 | 92.0 🏆 | 最复杂的 Skill |
| [Skills Hub](https://github.com/liuxingqitd/skills-hub) (桌面应用) | N/A | 6/7 🟢 | 89.0 🏆 | 不是 Skill，是平台 |

## 许可

MIT
