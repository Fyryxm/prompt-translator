# Prompt Engineering 知识库

> 来源：Anthropic 官方文档、PromptingGuide.ai、Lilian Weng 博客、OpenAI 文档
> 整理时间：2026-03-12

---

## 一、核心概念

### 什么是 Prompt Engineering？

> "Prompt Engineering 是与 LLM 沟通以引导其行为的方法，无需更新模型权重。" — Lilian Weng

**本质**：对齐（Alignment）+ 可控性（Steerability）

**关键洞察**：
- 这是一门实证科学，效果在不同模型间差异很大
- 需要"大量实验 + 启发式方法"
- 有些论文不值得 8 页，核心技巧几句话就能说清

---

## 二、基础技术

### 2.1 Zero-shot

直接给任务，不给示例。

```
Text: i'll bet the video game is a lot more fun than the film.
Sentiment:
```

**适用**：简单任务、模型已理解的任务

### 2.2 Few-shot

给 3-5 个示例，让模型理解期望。

```
Text: (lawrence bounces) all over the stage...
Sentiment: positive

Text: despite all evidence to the contrary, this clunker...
Sentiment: negative

Text: for the first time in years, de niro digs deep...
Sentiment: positive

Text: i'll bet the video game is a lot more fun than the film.
Sentiment:
```

**关键发现**（Zhao et al. 2021）：

| 偏差类型 | 描述 | 解决方案 |
|---------|------|---------|
| Majority Label Bias | 示例标签分布不均 | 保持标签平衡 |
| Recency Bias | 模型倾向重复最后的标签 | 随机化顺序 |
| Common Token Bias | 模型倾向生成常见词 | 校准概率 |

**示例选择技巧**：
- 语义相似性：选择与测试样本相似的示例（K-NN 聚类）
- 多样性：图方法选择代表性样本
- 对比学习：训练专用 embedding
- 不确定性采样：选择高熵样本

**示例顺序**：
- 随机化避免偏差
- 不同模型偏好不同顺序
- 验证集有限时，避免模型过度自信

### 2.3 Instruction Prompting

直接用指令代替示例。

```
Please label the sentiment towards the movie of the given movie review. 
The sentiment label should be "positive" or "negative".
Text: i'll bet the video game is a lot more fun than the film.
Sentiment:
```

**技巧**：
- 指定目标受众："Describe quantum physics to a 6-year-old"
- 指定安全边界："in language that is safe for work"
- 具体明确，避免"不要做什么"

---

## 三、进阶技术

### 3.1 Chain-of-Thought (CoT)

让模型逐步推理。

```
Let's think step by step.
```

**原理**：思维链激活模型的推理能力，减少跳步错误。

**适用场景**：
- 数学推理
- 逻辑问题
- 多步骤任务

**变体**：
- Zero-shot CoT："Let's think step by step"
- Few-shot CoT：给带推理的示例
- Auto-CoT：自动生成推理链

### 3.2 ReAct (Reasoning + Acting)

交替推理和行动。

```
Thought: 我需要查找 X 的信息
Action: Search[X]
Observation: [搜索结果]
Thought: 根据结果，我需要...
Action: ...
```

**优势**：
- 推理指导行动
- 行动获取信息支撑推理
- 可追溯、可解释

**适用场景**：
- 知识密集型任务（问答、验证）
- 决策任务（游戏、购物）

**局限**：
- 结构约束降低灵活性
- 依赖外部信息质量
- CoT 在某些任务上更强（事实幻觉 vs 结构约束）

### 3.3 Self-Consistency

多次采样取共识。

1. 用 CoT 生成多个推理路径
2. 采样多个答案
3. 取最常见的答案

**适用**：需要高置信度的任务

### 3.4 Tree of Thoughts (ToT)

探索多条推理路径。

```
        思考1
       /    \
    路径A   路径B
     /         \
  结果A      结果B
```

- 每个节点是一个"思考状态"
- 搜索算法（BFS/DFS）探索
- 评估函数剪枝

**适用**：复杂决策、创意任务

### 3.5 Meta Prompting

用 LLM 生成/优化提示词。

```
Task: 优化以下提示词
Original: [用户的原始提示词]
Requirements: [优化要求]
Output: 优化后的提示词
```

**核心思想**：提示词本身可以用提示词优化。

---

## 四、Agent 技术

### 4.1 AI Agent = 感知 + 决策 + 执行

```
用户输入 → 感知（理解意图）→ 决策（规划）→ 执行（调用工具）→ 反馈
                                    ↓
                              循环直到完成
```

### 4.2 Agent Components

| 组件 | 作用 |
|------|------|
| Memory | 记忆（短期/长期） |
| Planning | 规划（任务分解） |
| Tools | 工具（搜索、计算等） |
| Reflection | 反思（自我评估） |

### 4.3 Context Engineering

> "Context is king for agents"

- 上下文窗口管理
- 信息压缩与检索
- 相关性排序

---

## 五、优化技术

### 5.1 提示词优化流程

```
1. 定义成功标准（什么是"好"）
2. 写初版提示词
3. 测试 + 收集失败案例
4. 分析失败原因
5. 迭代优化
6. 重复 3-5
```

### 5.2 常见问题与解决

| 问题 | 解决方案 |
|------|---------|
| 输出不一致 | 增加示例、明确格式 |
| 幻觉 | CoT + RAG + 验证 |
| 理解错误 | 澄清指令、分割任务 |
| 格式混乱 | 明确输出模板 |
| 遗漏要点 | 检查清单 |

### 5.3 Few-shot 最佳实践

1. **数量**：3-5 个足够
2. **质量**：代表性强、正确率高
3. **多样性**：覆盖边界情况
4. **顺序**：随机化或按难度递增
5. **格式**：输入输出格式一致

---

## 六、实战模板

### 6.1 通用结构

```markdown
## Role
[角色定义]

## Context
[背景信息]

## Task
[具体任务]

## Requirements
[要求]

## Constraints
[限制]

## Output Format
[输出格式]

## Examples
[示例]
```

### 6.2 分类任务模板

```markdown
## Task
Classify the following text into one of the categories.

## Categories
- Category 1: [description]
- Category 2: [description]
- ...

## Examples
Text: [example 1]
Category: [label 1]

Text: [example 2]
Category: [label 2]

## Input
Text: [input]
Category:
```

### 6.3 生成任务模板

```markdown
## Role
You are a [role] who specializes in [domain].

## Task
Generate [output type] based on [input type].

## Guidelines
- Style: [formal/casual/technical/etc.]
- Length: [word count or range]
- Tone: [tone description]

## Constraints
- Do NOT [restrictions]
- MUST include [requirements]

## Output
[output format specification]
```

---

## 七、特殊技巧

### 7.1 角色设定

```
You are an expert [domain] with [X] years of experience in [specialty].
Your approach is [style characteristics].
You always [key behaviors].
```

### 7.2 输出控制

```
Output must be:
- Under [X] words
- In [format]
- Without [forbidden elements]
- Including [required elements]
```

### 7.3 思维链触发

```
Before answering, think through:
1. What is being asked?
2. What information do I have?
3. What steps should I take?
4. What could go wrong?
5. What is the best answer?
```

### 7.4 自我验证

```
After generating your answer, verify:
- Did I address all parts of the question?
- Is my reasoning sound?
- Are there any contradictions?
- Would [target audience] understand this?
```

---

## 八、资源链接

### 官方文档
- Anthropic: https://docs.anthropic.com/prompt-engineering
- OpenAI: https://platform.openai.com/docs/guides/prompt-engineering

### 学习资源
- PromptingGuide.ai: https://www.promptingguide.ai/
- Lilian Weng 博客: https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/
- Learn Prompting: https://learnprompting.org/

### 论文精选
- CoT: Wei et al. 2022
- ReAct: Yao et al. 2022
- ToT: Yao et al. 2023
- Self-Consistency: Wang et al. 2022

---

## 九、速查表

### 一句话技巧

| 技巧 | 一句话 |
|------|--------|
| CoT | "Let's think step by step" |
| 角色 | "You are a [role] with [experience]" |
| 格式 | "Output in [format]: [template]" |
| 限制 | "Do NOT [restriction]. MUST [requirement]" |
| 示例 | "Here are examples: [examples]" |
| 验证 | "Before finalizing, check: [criteria]" |
| 分步 | "Step 1: [...]. Step 2: [...]" |
| 对比 | "Compare [A] and [B] in terms of [criteria]" |

### 场景选择

| 场景 | 推荐 |
|------|------|
| 简单分类 | Few-shot (3-5 示例) |
| 复杂推理 | CoT + Few-shot |
| 需要工具 | ReAct |
| 高一致性 | Self-Consistency |
| 创意生成 | 角色设定 + 风格指南 |
| 代码生成 | PAL + 输出模板 |
| 知识问答 | RAG + CoT |

---

> 整理者：Rex
> 用途：支持 prompt-translator skill