# Smart-Spec

> 一句话输入，完整交付物输出。Universal Spec-to-Deliverables Generator.

## 什么是 Smart-Spec？

Smart-Spec 是一个 Claude Code Skill，将模糊的需求描述转化为完整的、结构化的交付物文档集。无论你说"我想做一个食堂预约系统"还是"帮我规划微服务架构"，它都能自动识别领域、引导关键决策、生成可直接执行的 `.md` 文档。

**核心差异化**：不是"写文档"，而是在生成前进行**歧义检测与强制决策**，避免传统 AI 输出中常见的"用通用填充掩盖模糊需求"问题。

## 核心特性

- **领域自动检测**：支持产品/技术/运维/商业/通用 5 大领域
- **智能澄清**：最多 5 个问题，每个附带 2-3 个选项，快速决策
- **一次性生成**：5-7 份自包含 `.md` 文档，含 Mermaid 图表
- **零占位符**：不会出现 TBD/TODO/[填写]，所有未知项使用具体假设值
- **AI-to-AI 协作**：输出格式优化为下游 Claude Code 会话可直接消费

## 5 大领域 × 对应交付物

| 领域 | 交付物集 |
|------|---------|
| 产品 | PRD + 用户故事 + 流程图 + 验收标准 + 路线图 |
| 技术 | 技术设计 + API 规范 + 数据模型 + 部署方案 + ADR |
| 运维 | SOP + 流程图 + RACI 矩阵 + 检查清单 + 培训指南 |
| 商业 | 商业计划 + 市场分析 + 财务模型 + GTM 策略 + 路演结构 |
| 通用 | 需求文档 + 范围定义 + 任务分解 + 风险登记 |

## 使用方式

在 Claude Code 中直接调用：

```bash
/smart-spec 我想做一个内部员工食堂预约系统
/smart-spec 帮我规划微服务架构拆分
/smart-spec 面向东南亚的跨境电商SaaS平台
```

也可以自然语言触发：

- "我有个想法..."
- "帮我写个 spec"
- "生成 PRD"
- "把这个需求拆解一下"
- "write a spec"
- "plan this project"

## 工作流程

```
用户输入（一句话）
    ↓
Phase 1: 领域检测（product / tech / ops / business / general）
    ↓
Phase 2: 智能澄清（3-5 个关键决策问题，附选项）
    ↓
Phase 3: 生成交付物（5-7 份 .md 文档 + Mermaid 图表）
    ↓
Phase 4: 质量门控（8 项自动检查）
    ↓
Phase 5: 结果呈现（汇总表 + 建议下一步）
```

## Benchmark 数据

经过 2 轮迭代、3 个测试用例（产品/技术/商业领域）、8 项量化断言的严格验证：

| 配置 | 通过率 | Tokens | 耗时 |
|------|--------|--------|------|
| **Smart-Spec V2** | **100%** (24/24) | 47.7K | 8m42s |
| Smart-Spec V1 | 95.8% (23/24) | 36.7K | 6m43s |
| 无 Skill 基线 | 29.2% (7/24) | 29.6K | 5m04s |

**核心断言通过率对比：**

| 断言 | With Skill | Baseline |
|------|-----------|----------|
| 领域检测 | 3/3 | 0/3 |
| 决策文档化 | 3/3 | 0/3 |
| Mermaid 图表 | 3/3 | 0/3 |
| 自包含文档 | 3/3 | 0/3 |
| 下一步行动 | 3/3 | 0/3 |
| 无占位符 | 3/3 | 3/3 |
| 一致命名 | 3/3 | 1/3 |

## 安装

将 `smart-spec/` 目录复制到你的 Claude Code 项目的 `.claude/skills/` 下：

```
your-project/
└── .claude/
    └── skills/
        └── smart-spec/
            └── SKILL.md
```

或全局安装到 `~/.claude/skills/`：

```bash
mkdir -p ~/.claude/skills/smart-spec
cp smart-spec/SKILL.md ~/.claude/skills/smart-spec/
```

## 输出示例

输入："我想做一个内部员工食堂预约系统"

输出目录：

```
canteen-booking-spec/
├── README.md                    # 索引与阅读指南
├── 00-requirements.md           # 确认的决策、MVP 范围、约束
├── 01-prd.md                    # 产品需求文档（13 个功能模块）
├── 02-user-stories.md           # 17 个用户故事 + 验收标准
├── 03-flows.md                  # 9 个 Mermaid 流程图
├── 04-acceptance-criteria.md    # 30+ Given/When/Then 测试场景
└── 05-roadmap.md                # 3 阶段路线图 + Sprint 分解
```

## 协议

[MIT License](LICENSE)

## 作者

libala (laveywang@gmail.com)
