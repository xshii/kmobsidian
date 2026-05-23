# Context Engineering for Coding Agents

来源：[Context Engineering for Coding Agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) — Birgitta Böckeler, 2026-01

## 定义
> Context engineering is curating what the model sees so that you get a better result. — Bharani Subramaniam

**核心思想**：不是把信息一股脑塞进 context window，而是**精挑细选 agent 能看到什么**。随着配置项爆炸式增长，这已成为开发者体验的关键部分。

---

## Context 的分类

### 可复用提示 Reusable Prompts
- **Instructions**：让 agent 执行特定操作（如"按这种方式写 E2E 测试"）
- **Guidance / Rules / Guardrails**：通用约定（如"测试要相互独立"）
- 两者常混用，但概念上可区分

### Context Interfaces（按需访问的接口）
- **Tools**：内置能力（bash、文件搜索等）
- **MCP Servers**：通过 Model Context Protocol 提供数据和操作的自定义程序
- **Skills**：描述额外资源/文档/脚本，LLM 按需 lazy load
- **文件系统**：对 codebase 的理解，依赖 [[AI-friendly codebase design]]

---

## 谁决定加载 context

| 决策方 | 特点 | 例子 |
|---|---|---|
| **LLM** | 支持无人值守，但有 non-determinism 风险 | Skills |
| **Human** | 可控，但自动化程度低 | Slash commands |
| **Agent Software** | 确定性触发 | Hooks |

---

## Context Size 管理
- context window 变大 **≠** 可以无脑堆信息；过多 context 会降低有效性、增加成本
- **增量构建**规则文件，不要一开始堆一大堆
- 模型在进步，半年前必需的 context 现在可能已不需要
- 工具层优化：压缩对话历史、优化工具表示（如 Claude Code 的 Tool Search Tool）
- **透明度关键**：用 `/context` 这类命令查看占用分布

---

## Claude Code 特性映射（2026-01）

| 特性 | 类型 | 加载方 | 例子 |
|---|---|---|---|
| CLAUDE.md | Guidance | CC（始终） | "用 yarn 不用 npm" |
| Rules | Guidance | CC（条件/路径作用域） | "*.sh 里变量用 ${var}" |
| Slash Commands | Instructions | Human | `/code-review` |
| Skills | 混合 | LLM/Human | JIRA 访问、React 规约 |
| Subagents | Instructions+Config | LLM/Human | E2E 测试、代码审查 |
| MCP Servers | 程序接口 | LLM | JIRA API、Playwright |
| Hooks | 脚本 | 生命周期事件 | 编辑后自动 prettier |
| Plugins | 分发机制 | — | 团队共享配置集合 |

> 趋势：Skills 正在吸收 slash commands 和 rules 的功能，特性列表预计会简化。

其他工具：GitHub Copilot、Cursor（"Apply intelligently" 类 Skills）、Roo Code（subagents 叫 "modes"）；`AGENTS.md` 在尝试标准化主 rules 文件。

---

## 反模式与风险

### 控制的幻觉 Illusion of Control
- 虽叫 "engineering"，最终执行仍依赖 LLM 的解释
- context engineering 提升的是**概率**而非确定性 → 警惕"确保它做 X""防止 hallucination"这类过度承诺
- 与 [[AI 4 Coding]] 的"概率思维"一脉相承

### 分享配置的陷阱
- 分享者和接收者的 context 要足够相似（团队内 > 网上陌生人）
- 容易过度工程化：复制粘贴不必要的指令
- 复制陌生人配置可能造成指令重复、矛盾，或误把锅甩给 agent

---

## 最佳实践
1. **增量构建**规则，不要预先堆积
2. **审视 codebase 本身**作为 context 的质量
3. **监控占用**（`/context`）
4. **概率思维**，按风险选监督级别
5. **路径作用域** rules 限制膨胀
6. **任务分离**：大任务用 subagents 提供独立 context

---

## 相关
- [[AI 4 Coding]] — To vibe or not to vibe（概率思维、风险评估）
- [[AI-friendly codebase design]] — Thoughtworks radar
- [[MCP]] — Model Context Protocol
- 同系列：Humans and Agents in Software Engineering Loops / Harness Engineering / Pushing AI Autonomy
