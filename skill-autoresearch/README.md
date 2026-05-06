# Skill Autoresearch

对已有 skill（AI agent 指令文件）进行系统性分析和迭代优化，提升 SKILL.md 的结构完整性、指令清晰度和实际执行效果。

核心理念来自 autoresearch：不是一次性给出建议就结束，而是通过「分析 → 修改 → 实验 → 评估 → 再改」的循环，用实际执行效果来驱动改进。

## 目录结构

```
skill-autoresearch/
├── SKILL.md                    # 主指令文件（skill 入口，含 frontmatter + 完整流程定义）
├── CHANGELOG.md                # 版本变更记录
├── README.md                   # 本文件：安装与使用说明
└── references/
│   ├── eval-protocol.md        # 执行评估协议（隔离等级、测试样例设计、评分表、稳定性检查）
│   ├── scoring-criteria.md     # 评分标准详细说明（结构/指令/执行三维度检查项与分值）
│   └── batch-inspection.md     # 模式二：批量巡检（流程、输出格式、示例）
```

## 安装

### 方式一：Claude Code（推荐）

将整个 `skill-autoresearch/` 目录复制到 Claude Code 的 skills 目录下：

```bash
# 全局安装（所有项目可用）
cp -r skill-autoresearch/ ~/.claude/skills/

# 项目级安装（仅当前项目可用）
cp -r skill-autoresearch/ <项目根目录>/.claude/skills/
```

安装后，在对话中输入 `/skill-autoresearch` 即可触发。

### 方式二：Cursor

将目录复制到 Cursor 的 skills 目录下：

```bash
cp -r skill-autoresearch/ <项目根目录>/.cursor/skills/
```

### 方式三：其他 AI Agent 平台

本 skill 的指令适用于任何支持 SKILL.md 格式的 AI agent 平台（Codex、OpenClaw 等）。将目录放到对应平台的 skill 注册路径下即可。如平台不支持 SKILL.md frontmatter，可保留正文内容作为 prompt 模板使用。

## 使用方法

### 单 Skill 优化（最常用）

当你想对某个具体 skill 进行深度分析和改进时：

```
/skill-autoresearch 帮我优化 code-review 这个 skill
/skill-autoresearch 帮我把 xxx skill 优化到 80 分以上
/skill-autoresearch xxx skill 效果不太好，帮我看看有什么问题
```

提供两种模式：
- **诊断模式**（默认）：分析问题、输出报告，你决定改什么
- **目标分模式**：设定目标分，自动迭代直到达标

### 批量巡检

当你想一次性扫描所有 skill 的质量状况时：

```
/skill-autoresearch 帮我巡检所有 skill
/skill-autoresearch 检查 skills 目录下所有 skill 的质量
```

输出排名表、横向对比、共性问题、功能重复检测和改进优先级。

### 跨仓库整合判断

当你想评估某个 skill 是否适合迁移到另一个仓库时：

```
/skill-autoresearch 评估 code-review 能不能搬到 xxx 仓库
```

会附加「整合判断」段，对每个能力点给出三态结论：直接采纳 / 需重新设计 / 应放弃。

## 触发关键词

以下表述都会触发本 skill：

- 「优化 skill」「改进 skill」
- 「skill 质量检查」「skill 审查」「巡检所有 skill」
- 「skill 效果不太好」「skill 输出不稳定」
- 「每次执行结果差异很大」「skill 跑出来不对」
- 修改完 SKILL.md 后想验证效果

## 评分体系

三个维度各 100 分，根据 skill 类型加权计算总分：

| 维度 | 检查重点 |
|------|----------|
| 结构分 | Frontmatter 完整性、流程结构、示例覆盖、资源引用、篇幅控制 |
| 指令分 | 无歧义、边界条件覆盖、输出格式、解释 Why、触发描述 |
| 执行分 | 格式符合度、内容完整性、准确性、稳定性（通过实际运行验证） |

档位：90+ 优秀 / 70-89 良好 / 50-69 需修复 / <50 严重缺陷

## 版本

当前版本 v1.4.1，详见 [CHANGELOG.md](CHANGELOG.md)。