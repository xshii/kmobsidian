# AI 4 Coding

## 如何判断 AI 生成的代码是否需要检视？

来源：[To vibe or not to vibe](https://martinfowler.com/articles/exploring-gen-ai/to-vibe-or-not-vibe.html) — Birgitta Böckeler, 2025-09

### Vibe Coding 定义
> letting AI generate code without looking at the code

完全信任 AI 输出、跳过人工审查的做法。它本身**不是反模式**，是否合适取决于上下文。

### 核心立场
不要二元对立（"全 vibe" vs "全审查"），而是**按风险动态调整审查强度**。目标是培养直觉，而不是套用流程清单。

---

## 三维风险评估框架

### 1. 概率 Probability：AI 犯错的概率有多大
- 工具质量（模型、提示编排、代码库集成度）
- 技术栈在训练数据中是否常见
- 解决方案的复杂度
- AI 能访问的上下文深度
- 代码库是否"AI 友好"（模块化、清晰边界）

### 2. 影响 Impact：错误未被察觉的后果有多大
- 关键自问："Would you ship this if you were on call tonight?"
- 辐射半径（是否影响多个消费者）
- 生产代码 vs 试验代码

### 3. 可见性 Detectability：AI 犯错后被发现的概率
- 测试覆盖率
- 类型系统强度
- 对代码库的熟悉度
- 现有反馈机制

### 滑动标度
| 概率  | 影响  | 可见性 | 策略              |
| --- | --- | --- | --------------- |
| 低   | 低   | 高   | Vibe coding 可接受 |
| 高   | 高   | 低   | 需要高度审查          |
| 中   | 中   | 中   | 大多数情况，按需调整      |

---

## 需要的两类技能

- **新技能**：理解工具特性、AI 的能力边界、充分的 prompt 设计
- **传统技能**：测试、系统知识、代码审查、代码可维护性

---

## 案例：遗留系统逆向工程
客户项目用 AI 协助生成功能描述：
- **概率**（中）：模型不稳定 + 缺完整后端代码 → 多次验证、做二进制反汇编分析
- **影响**（中）：影响数千外部合作伙伴 → 分阶段灰度推出
- **可见性**（中）：无测试套件 → 邀请领域专家审查、建立功能对标测试

---

## 关键引语
> The goal is not to slow yourself down with checklists, but to grow intuitive habits that help you navigate the line between leveraging AI's capabilities while reducing the risk of its downsides.

---

## 延伸概念（待整理）
- [[Context Engineering for Coding Agents]] — 同系列文章，把"概率思维"延伸到上下文工程
- [[AI-friendly code design]] — Thoughtworks radar 提到的"AI 友好代码"
- [[Vibe Coding]] — 单独的术语溯源（Karpathy 提出）
- [[Code Review for AI]] — 与传统 code review 的差异
- [[Prompt Design for Coding]]
