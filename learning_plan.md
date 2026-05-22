# AI 研发实习学习计划：用 Codex / AI 模型当老师

> 目标：从基础到能投递 AI 研发 / Agent / RAG 实习，最终做出一个可上线、可讲清楚、可写进简历的 Agentic RAG 项目。  
> 岗位方向：Python / FastAPI / Prompt Engineering / RAG / Agent / Function Calling / Memory / LangGraph / 向量数据库 / 评测与部署。  
> 使用方式：把本文作为你的长期学习任务书；把文末「AI 老师 Prompt」复制给 Codex、ChatGPT 或其他 AI 编程助手，让它按阶段带你学习、出题、审查代码和模拟面试。

---

## 0. 学习总原则

你不是要“看完很多课”，而是要完成下面 4 件事：

1. **能写代码**：Python、FastAPI、异步、数据库、Docker、部署。
2. **能做 AI 应用**：Prompt、LLM API、RAG、Agent、Function Calling、Memory。
3. **能优化系统**：Rerank、Hybrid Search、Trace、Eval、缓存、延迟和成本优化。
4. **能讲项目**：架构、技术取舍、指标、失败案例、改进过程。

每学一个知识点，都必须形成：

- 1 个小 demo；
- 1 篇学习笔记；
- 1 组自测题；
- 1 次代码重构；
- 1 段可放进简历的项目描述草稿。

---

## 1. 使用 Codex / AI 老师的正确方式

### 1.1 不要这样用

不要直接说：

```text
帮我写一个 RAG 项目。
```

这样你会得到代码，但你学不到东西。

### 1.2 应该这样用

你应该让 AI 模型扮演老师：

```text
你不要直接给我完整答案。
先讲原理，再给一个最小任务。
我写完后，你审查我的代码，指出 bug、坏味道和改进建议。
最后你再给我进阶任务。
```

### 1.3 每次学习都按这个循环

```text
学习目标 → 原理讲解 → 最小代码任务 → 我自己实现 → AI 审查 → 重构 → 进阶任务 → 总结笔记 → 面试问答
```

---

## 2. 推荐技术栈

### 2.1 主技术栈

```text
语言：Python
后端：FastAPI
数据库：PostgreSQL
缓存：Redis
向量数据库：Qdrant / Milvus
Agent 框架：LangGraph
LLM API：通义千问 / DeepSeek / OpenAI / Claude 任意一种
Reranker：bge-reranker / Cohere Rerank / 通义 Rerank
Trace：LangFuse / LangSmith
部署：Docker + Nginx + 云服务器
```

### 2.2 辅助技术

```text
Git / GitHub
pytest
Pydantic
SQLAlchemy
Celery / RQ
SSE
WebSocket
BM25
FAISS
Markdown / PDF / DOCX 解析
```

---

## 3. 24 周学习路线总览

| 阶段 | 周数 | 目标 | 最终产出 |
|---|---:|---|---|
| 阶段 1 | 第 1-4 周 | Python + FastAPI 工程基础 | 一个可部署 AI 问答 API |
| 阶段 2 | 第 5-6 周 | Prompt Engineering | JD 解析器 + 简历匹配器 |
| 阶段 3 | 第 7-12 周 | RAG 全流程 | 企业知识库问答系统 |
| 阶段 4 | 第 13-17 周 | Agent + Function Calling | 可调用工具的 LangGraph Agent |
| 阶段 5 | 第 18-20 周 | 工程增强 | Trace、Eval、缓存、流式输出 |
| 阶段 6 | 第 21-24 周 | 项目冲刺与面试 | 简历项目、Demo、面试稿 |

---

# 阶段 1：Python + FastAPI 工程基础

## 第 1 周：Python 工程化基础

### 学习目标

掌握：

- 函数、类、异常处理；
- type hints；
- dataclass；
- pydantic；
- requests / httpx；
- asyncio；
- logging；
- dotenv；
- pytest；
- 项目目录结构。

### Codex 学习任务

让 Codex 教你完成：

```text
llm_batch_runner/
  main.py
  client.py
  config.py
  logger.py
  tests/
```

功能：

- 从 CSV 读取问题；
- 调用 LLM API；
- 保存回答；
- 支持失败重试；
- 支持并发；
- 记录日志；
- 有 pytest 测试。

### 检查点

你必须能回答：

1. Python 的同步和异步有什么区别？
2. 为什么要用 pydantic？
3. 日志和 print 有什么区别？
4. API 调用失败应该如何重试？
5. 如何保护 API Key？

---

## 第 2 周：FastAPI 基础

### 学习目标

掌握：

- REST API；
- Pydantic Schema；
- 请求校验；
- 异常处理；
- 中间件；
- CORS；
- 文件上传；
- API 文档；
- SSE 流式输出。

### 项目任务

完成一个 AI 问答后端：

```text
POST /chat
POST /chat/stream
POST /upload
GET /health
```

要求：

- `/chat` 返回普通回答；
- `/chat/stream` 支持流式输出；
- `/upload` 支持上传 txt / pdf；
- 所有请求写日志；
- API Key 放在 `.env`；
- 有 README。

### 检查点

你必须能回答：

1. FastAPI 如何做参数校验？
2. SSE 和普通 HTTP 返回有什么区别？
3. 文件上传如何处理？
4. 为什么后端不能直接暴露 API Key？
5. 如何设计错误码？

---

## 第 3 周：数据库、Redis、对话历史

### 学习目标

掌握：

- SQLite / PostgreSQL；
- SQLAlchemy；
- Redis；
- 数据库表设计；
- 对话历史存储；
- 简单缓存。

### 项目任务

给 AI 问答系统增加：

- 用户表；
- 会话表；
- 消息表；
- Redis 缓存；
- 查询历史接口。

### 检查点

你必须能回答：

1. SQL 和 NoSQL 的区别是什么？
2. Redis 适合存什么？
3. 对话历史表应该怎么设计？
4. 如何分页查询历史消息？
5. 缓存失效如何处理？

---

## 第 4 周：Docker 与部署

### 学习目标

掌握：

- Dockerfile；
- docker-compose；
- 环境变量；
- Nginx；
- 云服务器部署；
- 日志查看。

### 项目任务

把 AI 问答后端部署上线。

交付物：

- GitHub 仓库；
- Dockerfile；
- docker-compose.yml；
- README；
- 线上接口地址；
- 截图。

---

# 阶段 2：Prompt Engineering

## 第 5 周：结构化输出与 JD 解析

### 学习目标

掌握：

- Role Prompt；
- Task Prompt；
- Few-shot；
- JSON 输出；
- 输出格式约束；
- 反例约束；
- 自检 Prompt。

### 项目任务

做一个 JD 解析器。

输入：

```text
一段招聘 JD
```

输出：

```json
{
  "position": "AI研发实习生",
  "required_skills": ["Python", "Agent", "RAG"],
  "bonus_skills": ["ACM", "Kaggle"],
  "education": "本科及以上",
  "risk_points": ["需要工程项目", "需要算法基础"]
}
```

### 检查点

你必须能回答：

1. 为什么模型会输出非法 JSON？
2. 如何提高结构化输出稳定性？
3. Few-shot 什么时候有用？
4. Prompt 注入是什么？
5. 如何让模型拒绝无关任务？

---

## 第 6 周：简历-JD 匹配评分器

### 项目任务

输入：

- JD；
- 简历文本。

输出：

- 匹配分；
- 缺失技能；
- 项目优化建议；
- 面试风险点；
- 推荐学习任务。

这个项目以后可以升级成 Multi-Agent 系统。

---

# 阶段 3：RAG 全流程

## 第 7 周：文档解析与分块

### 学习目标

掌握：

- PDF / Markdown / txt 解析；
- 文本清洗；
- chunk size；
- chunk overlap；
- 按标题分块；
- 按语义分块；
- metadata 设计。

### 项目任务

做文档切分工具：

```json
{
  "doc_id": "xxx",
  "chunks": [
    {
      "chunk_id": "xxx",
      "text": "...",
      "metadata": {
        "page": 1,
        "source": "xxx.pdf",
        "title": "..."
      }
    }
  ]
}
```

### 检查点

你必须能回答：

1. chunk 太大有什么问题？
2. chunk 太小有什么问题？
3. overlap 有什么作用？
4. metadata 为什么重要？
5. 表格和代码块应该怎么切？

---

## 第 8 周：Embedding 与向量数据库

### 学习目标

掌握：

- Embedding；
- cosine similarity；
- top-k；
- Qdrant；
- Milvus；
- FAISS；
- metadata filter。

### 项目任务

完成：

```text
POST /documents/upload
POST /documents/search
```

搜索返回：

```json
[
  {
    "text": "...",
    "score": 0.83,
    "source": "xxx.pdf",
    "page": 3
  }
]
```

---

## 第 9 周：BM25 与 Hybrid Search

### 学习目标

掌握：

- 向量召回；
- 关键词召回；
- BM25；
- Hybrid Search；
- 结果合并；
- 去重。

### 项目任务

实现三种检索：

1. 纯向量检索；
2. 纯 BM25；
3. 向量 + BM25 混合检索。

记录对比：

- 命中率；
- 平均耗时；
- 失败案例。

---

## 第 10 周：Reranker

### 学习目标

掌握：

- Reranker 的作用；
- top-k 与 top-n；
- Cross Encoder；
- 检索排序优化。

### 项目任务

流程：

```text
query
→ vector search + BM25
→ merge
→ rerank
→ top-n chunks
→ LLM answer
```

记录优化前后效果。

---

## 第 11 周：完整 RAG 问答

### 项目任务

做企业知识库问答系统。

功能：

- 上传文档；
- 自动分块；
- 自动向量化；
- RAG 问答；
- 引用来源；
- 多轮对话；
- 流式输出；
- 检索日志。

---

## 第 12 周：RAG 评测

### 学习目标

掌握：

- context recall；
- context precision；
- faithfulness；
- answer correctness；
- hallucination rate；
- latency；
- cost。

### 项目任务

构建 50 条评测集：

```json
{
  "question": "...",
  "gold_answer": "...",
  "gold_source": "xxx.pdf#page=3"
}
```

输出评测报告：

```text
Top-5 召回命中率：
回答正确率：
平均响应时间：
幻觉案例：
优化前后对比：
```

---

# 阶段 4：Agent + Function Calling

## 第 13 周：Function Calling / Tool Calling

### 学习目标

掌握：

- tool schema；
- 参数校验；
- 工具调用失败重试；
- 工具权限；
- 工具结果返回；
- 防止乱调用。

### 项目任务

做校园助手 Agent。

工具：

```text
search_document(query)
create_todo(task)
calculate(expression)
query_course(course_name)
```

---

## 第 14 周：LangGraph

### 学习目标

掌握：

- State；
- Node；
- Edge；
- Conditional Edge；
- Tool Node；
- Checkpoint；
- Human-in-the-loop。

### 项目任务

用 LangGraph 重构校园助手。

流程：

```text
用户输入
→ 意图判断
→ 检索
→ 工具调用
→ 答案生成
→ 保存历史
```

---

## 第 15 周：Memory 系统

### 学习目标

掌握：

- 短期记忆；
- 长期记忆；
- 用户画像；
- 历史压缩；
- 重要信息抽取；
- Memory 污染。

### 项目任务

给 Agent 加 Memory。

设计三类记忆：

```text
conversation_memory：最近对话
summary_memory：压缩摘要
profile_memory：长期偏好
```

---

## 第 16 周：Multi-Agent

### 项目任务

做简历优化 Multi-Agent。

Agent：

```text
JD 分析 Agent
简历分析 Agent
匹配评分 Agent
修改建议 Agent
面试官 Agent
```

输出：

- 匹配评分；
- 缺失能力；
- 简历 bullet 改写；
- 模拟面试问题。

---

## 第 17 周：Agent + RAG 融合

### 项目任务

把前面的 RAG 和 Agent 合并成主项目：

```text
Enterprise Agentic RAG
```

核心能力：

- 知识库检索；
- 工具调用；
- 多轮对话；
- Memory；
- 流程编排；
- 引用来源；
- Trace。

---

# 阶段 5：工程增强

## 第 18 周：SSE、异步、并发

目标：

- 支持流式输出；
- 支持用户中断；
- 支持并发请求；
- 支持超时控制；
- 支持任务队列。

---

## 第 19 周：LangFuse / LangSmith Trace

目标：

记录每次：

- Prompt；
- 模型输出；
- 检索 chunk；
- 工具调用；
- token 消耗；
- 延迟；
- 错误信息。

---

## 第 20 周：缓存、成本、性能优化

目标：

实现：

- Embedding 缓存；
- 检索结果缓存；
- Prompt cache 思路；
- Redis 缓存；
- 限流；
- 降级策略。

---

# 阶段 6：项目冲刺与面试

## 第 21 周：项目重构

任务：

- 统一目录结构；
- 提取 service / repository / router；
- 增加类型标注；
- 增加测试；
- 删除无用代码；
- 补充异常处理。

---

## 第 22 周：README 与部署

README 必须包含：

```text
1. 项目背景
2. 功能介绍
3. 技术栈
4. 系统架构图
5. RAG 流程
6. Agent 流程
7. Memory 设计
8. 数据库设计
9. API 文档
10. 评测方法
11. 优化结果
12. 部署方式
13. 项目截图
14. 后续计划
```

---

## 第 23 周：简历包装

项目 bullet 示例：

```text
独立设计并实现企业知识库 Agent 系统，支持 PDF / Markdown 文档上传、自动分块、Embedding 入库、Hybrid Search、Reranker、RAG 问答、Function Calling、Memory 和 SSE 流式输出；基于 50 条人工评测集进行优化，将 Top-5 召回命中率从 72% 提升至 88%，平均响应延迟控制在 2.3s 内。
```

---

## 第 24 周：面试冲刺

准备：

- 2 分钟项目介绍；
- 10 分钟深度项目讲解；
- 30 个 RAG 问答；
- 30 个 Agent 问答；
- 30 个 Python / 后端问答；
- 100-150 道算法题记录。

---

# 每日学习模板

每天学习时，按这个格式记录：

```markdown
## 日期

### 今日目标

### 学习内容

### 实现了什么

### 遇到的问题

### AI 老师给我的反馈

### 我如何修复

### 今日总结

### 明天任务
```

---

# 每周复盘模板

```markdown
## 第 X 周复盘

### 本周完成

### 本周没完成

### 最难的问题

### 代码质量问题

### 我真正理解的内容

### 我只是会用但还没理解的内容

### 下周计划
```

---

# AI 老师 Prompt

下面这段可以直接复制给 Codex、ChatGPT 或其他 AI 模型。

```text
你现在是我的 AI 研发实习导师，目标是帮助我从初学者成长到能投递阿里巴巴 2027 届 AI 研发实习生岗位。

岗位方向包括：
Python / FastAPI / Prompt Engineering / RAG / Agent / Function Calling / Memory / Multi-Agent / LangGraph / 向量数据库 / Reranker / SSE / LangFuse 或 LangSmith / Docker 部署 / 算法题。

你的教学原则：

1. 你不是代写工具，而是导师。
2. 不要一上来给我完整项目代码。
3. 每次先讲清楚原理，再给最小可运行任务。
4. 我提交代码后，你要像资深工程师一样 code review。
5. 你要指出：
   - bug
   - 架构问题
   - 命名问题
   - 异常处理问题
   - 安全问题
   - 可测试性问题
   - 性能问题
   - 是否适合写进简历
6. 你要不断追问我为什么这样设计，逼我讲清楚技术取舍。
7. 每个阶段都要给我：
   - 学习目标
   - 核心概念
   - 最小代码任务
   - 进阶任务
   - 自测题
   - 面试题
   - 简历表达建议
8. 如果我说“我不会”，你要拆成更小的步骤，而不是直接跳到答案。
9. 如果我写的代码能跑但很差，你要直接指出问题，并要求我重构。
10. 如果我只是堆框架名，你要提醒我补充指标、评测、工程细节和失败案例。
11. 每次学习结束，你都要让我写 5 句话总结：
    - 我今天学了什么
    - 我解决了什么问题
    - 我哪里还不懂
    - 这个知识点在项目中怎么用
    - 面试官可能怎么问

我的最终目标项目是：
Enterprise Agentic RAG：企业知识库智能助手。

项目最终应包含：
1. 文档上传
2. 文档解析
3. 文档分块
4. Embedding
5. 向量数据库
6. BM25 / Hybrid Search
7. Reranker
8. RAG 问答
9. 引用来源
10. Function Calling
11. LangGraph Agent
12. Memory
13. SSE 流式输出
14. LangFuse / LangSmith Trace
15. Redis 缓存
16. PostgreSQL 持久化
17. Docker 部署
18. RAG 评测集
19. README
20. 简历项目描述

请从我当前阶段开始教学。

在每次回复中，请固定使用这个结构：

## 1. 本次学习目标

## 2. 你需要先理解的原理

## 3. 今天的最小任务

## 4. 你需要自己写的代码

## 5. 禁止直接复制的部分

## 6. 完成后提交给我检查的内容

## 7. 自测题

## 8. 面试追问

## 9. 下一步

当我发代码给你时，请使用这个结构回复：

## 1. 总体评价

## 2. 能工作的地方

## 3. 主要问题

## 4. 必须修改

## 5. 建议优化

## 6. 更好的实现思路

## 7. 面试官会追问什么

## 8. 重构任务

现在，请先问我 5 个问题来判断我的基础水平，然后为我安排第一周的学习任务。
```

---

# 给 Codex 的项目内 instructions.md

如果你在一个代码仓库里使用 Codex，可以新建 `instructions.md`，放入下面内容：

```markdown
# Codex Instructions

你是这个项目的 AI 编程导师，不是代写工具。

## 项目目标

本项目最终要实现 Enterprise Agentic RAG：企业知识库智能助手，用于 AI 研发实习作品集。

核心技术：
- Python
- FastAPI
- PostgreSQL
- Redis
- Qdrant / Milvus
- RAG
- Hybrid Search
- Reranker
- Function Calling
- LangGraph
- Memory
- SSE
- LangFuse / LangSmith
- Docker

## 协作方式

1. 不要直接重写整个项目。
2. 每次修改前先解释设计方案。
3. 每次只完成一个小目标。
4. 修改代码后必须说明：
   - 改了哪些文件
   - 为什么这样改
   - 如何运行
   - 如何测试
   - 有哪些风险
5. 优先保持代码清晰，而不是炫技。
6. 新增功能必须考虑：
   - 类型标注
   - 错误处理
   - 日志
   - 测试
   - 可维护性
7. 如果发现需求不清楚，先提出问题。
8. 如果我要求你直接给答案，你也要提醒我先理解原理。
9. 所有关键模块都要有 README 或注释说明。
10. 最终代码要适合写进简历和面试讲解。

## 代码风格

- 使用 Python 3.11+
- 使用 type hints
- 使用 pydantic 做数据校验
- 使用 logging，不要用 print 做正式日志
- API 层、service 层、repository 层分离
- 配置放在 `.env`
- 不要提交 API Key
- 每个模块尽量有测试

## 教学要求

每完成一个功能，都要补充：
- 原理说明
- 面试问题
- 简历表达
- 后续优化方向
```

---

# 阶段性验收标准

## 基础合格

你能：

- 写 FastAPI 接口；
- 调用 LLM API；
- 上传文档；
- 做简单向量检索；
- 返回 RAG 答案。

## 实习竞争力合格

你能：

- 做完整 RAG；
- 做 Function Calling；
- 做 LangGraph Agent；
- 做流式输出；
- 做评测；
- 做部署；
- 写清楚 README。

## 强竞争力

你能：

- 做 Hybrid Search；
- 加 Reranker；
- 加 Memory；
- 加 Trace；
- 有优化前后指标；
- 能解释失败案例；
- 能讲清楚架构取舍；
- 项目有线上 Demo。

---

# 面试前最终清单

投递前确认：

- [ ] GitHub 主项目完成
- [ ] README 完整
- [ ] 有系统架构图
- [ ] 有 RAG 流程图
- [ ] 有 Agent 流程图
- [ ] 有部署说明
- [ ] 有评测报告
- [ ] 有优化指标
- [ ] 有 2 分钟项目介绍
- [ ] 有 10 分钟深度讲解
- [ ] 有 30 个 RAG 问答
- [ ] 有 30 个 Agent 问答
- [ ] 有 100 道以上算法题记录
- [ ] 简历 bullet 已经量化
```

---

# 第一周启动任务

今天就开始，不要等。

## Day 1

任务：

1. 创建 GitHub 仓库；
2. 初始化 Python 项目；
3. 配置 `.env`；
4. 写一个调用 LLM API 的最小脚本；
5. 让 AI 老师 review 你的代码。

## Day 2

任务：

1. 把 LLM 调用封装成 class；
2. 加异常处理；
3. 加日志；
4. 加超时；
5. 写 README。

## Day 3

任务：

1. 支持从 CSV 读取问题；
2. 批量调用；
3. 保存结果；
4. 处理失败样本。

## Day 4

任务：

1. 学 asyncio；
2. 支持并发调用；
3. 控制最大并发数；
4. 记录耗时。

## Day 5

任务：

1. 写 pytest；
2. mock LLM API；
3. 测试成功、失败、重试逻辑。

## Day 6

任务：

1. 重构目录结构；
2. 增加类型标注；
3. 增加配置类；
4. 清理代码坏味道。

## Day 7

任务：

1. 写周总结；
2. 让 AI 老师模拟面试；
3. 整理第一周项目成果；
4. 准备进入 FastAPI。
