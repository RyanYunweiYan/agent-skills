---
name: knowledge-base
description: Personal knowledge graph management with atomic storage, brain.json index, and retrieval/ingestion protocols. Handles knowledge ingestion, semantic retrieval via graph traversal, YAML metadata maintenance, and batch processing.
---

# 个人知识库管理协议

user 在 `<knowledge-base-path>/` 维护个人知识库，AI 负责日常检索和维护，Git 做版本控制。

## 最高原则

**AI 管结构，user 管内容。一字不动。**

## 系统架构

### 1. 物理存储层：原子化 + 一字不改
- 平铺式存放，只保留最基础的分类文件夹（books/notes/projects/work/）。
- 每条独立的知识、笔记、采访独立成一个 Markdown 文件。
- 正文部分绝对禁止 AI 增删改查哪怕一个标点符号。

### 2. 文件级 YAML 元数据
- 每个文件顶部用 YAML frontmatter 记录**自身属性**。
- YAML 字段规范：
  ```yaml
  ---
  id: 20260220-1845
  origin: external            # external / self
  summary_for_ai: "80-150字，一句话概括核心观点，包含关键概念词便于检索"
  source: 来源描述             # "公众号"、"播客"、"短视频"、"self-thinking"等
  date: 2026-02-20            # 可选，内容产生日期
  user_insights:              # 可选，提取自正文中 user 的【【】】批注
    - "批注内容"
  highlights:                 # 可选，提取自正文中 user 用 == 或 ＝＝ 标记的金句
    - "高亮金句"
  content_map:                # 正文超 200 行时必须生成
    - "L1-L45: 区块主题概括"
    - "L46-L120: 区块主题概括（核心）"
  ---
  ```
- **注意**：`related_nodes` 不再存储在文件 YAML 中，图关系统一由 `brain.json` 管理。
- **批注约定**：`【【批注内容】】` → 正文原封不动保留 + YAML `user_insights` 提取。
- **划线约定**：`==划线内容==` 或 `＝＝划线内容＝＝` → 正文原封不动保留 + YAML `highlights` 提取。

### 3. 图索引层：brain.json
- `<knowledge-base-path>/brain.json` 是整个知识库的"大脑索引"。
- 包含：所有节点元数据（id、file、summary、concepts）、所有双向边（含 strength）、主题星团（clusters）、访问统计。
- AI 读一次 brain.json 即可获得全库全貌，不再需要 Grep 扫描多个文件。
- **brain.json 是图关系的唯一数据源**，单个文件不存储关联信息。

## 检索协议

```
1. Read brain.json（1 次 Read，拿到全图）
2. 在 nodes 的 concepts + summary 中匹配查询关键词
3. 沿 edges 扩展相关节点（在 brain.json 内完成，不需额外 Read）
4. 按 strength + access_count 排序，选出最相关的 2-5 个节点
5. 只 Read 最终需要的原文件（定向读取，长文件用 content_map 定位区块）
6. 更新被访问节点的 access_count 和 last_access（写回 brain.json）
```

**禁止**：
- 一次性读取所有知识库文件。
- user 没提及知识库时主动读取知识库内容。
- 使用 Grep 全库扫描（已被 brain.json 查询替代）。

## 入库协议

### 拆分判断（user 经常一股脑说很多内容，AI 必须主动判断是否拆分）
- **拆**：两个观点各自独立成立、会连接到不同节点群、未来会被不同关键词分别检索到。判断标准：如果两个观点能分别出现在不同的对话场景中被引用，就该拆。
- **不拆**：观点之间是递进关系（A 是 B 的前提或推论）、拆开后单篇太薄没有独立价值、本质是同一核心洞察的不同角度。

### 标准入库流程
```
1. user 提供内容（对话粘贴或文件路径）
1.5. 判断是否需要拆分为多篇（按上方拆分规则）
2. 润色 → 展示给 user 确认（默认行为）
   - user 说"直接记录/直接入库"时跳过润色，原文直接入库
   - user 确认后（或跳过润色时）进入下一步
3. 生成文件 YAML 元数据（id、origin、summary_for_ai、content_map 等）
4. 提取 ==高亮== 和 【【批注】】
5. 写入目标文件（books/notes/projects/work/）
6. Read brain.json → 在 concepts + summary 中匹配找 top-10 候选关联 → 添加节点 + 双向 edges + 分配 clusters → 写回 brain.json
7. Git commit + push
```

### 批量入库
user 一次性提供多篇文章时，目测超 200 行的立即提醒 user 先存为单独的 .md 文件并提供路径，AI 不在对话中处理长文本。拿到文件路径后：
1. 每篇派子 agent 并行处理（读文件 → 生成 YAML → 写入知识库）
2. 全部完成后统一更新 brain.json（加节点、加双向 edges、分配 clusters）
3. 统一 Git commit + push

### 超长文本处理
- 触发条件：正文超过 200 行。
- **长文章必须走文件方案**：当 user 在对话中粘贴的文章目测超过 200 行时，**立即拒绝处理**，提醒 user 先存为本地文件并告知路径。不要闷头开始干。AI 拿到文件路径后用 Python 脚本直接读文件 → 提取 `==` / `【【】】` → 生成 YAML → 清理正文 → 写入目标文件。原因：AI 输出 token 逐字生成，几百行文本写入极慢，走文件方案可从 2 小时+ 缩短到 2 分钟。
- 超 200 行的文件必须生成 `content_map`（行号范围格式）。

## brain.json 维护规则

- **入库时**：添加新节点，基于 concepts 相似度找关联，创建双向 edges，分配到 1+ 个 clusters。
- **检索时**：更新 access_count 和 last_access。
- **边的强度**：strong（内容直接互补/递进）、normal（共享概念但角度不同）、weak（间接相关）。
- **星团非互斥**：一个节点可属于多个 clusters，交界处的概念不需要二选一。
- **同步纪律**：任何改动 brain.json 后都要写回文件并 Git commit。

## 内容原则

- 所有内容原文保留，禁止压缩、摘要、改写。
- user 入库前已做筛选，AI 没有资格做第二次筛选。
- AI 仅做：YAML 元数据生成、文件分类归档、markdown 格式处理（标题层级、缩进、列表符号）。
- 缺标题时补充中立、准确的标题，不得带判断色彩。
- 语言原则：严格保持原始记录语言，禁止翻译或中英混排。
- **默认润色后确认再入库**：user 提供口语化内容时，AI 先润色（结构化、去口语冗余、保留原意）展示给 user 确认，确认后再写入。user 说"直接记录"时跳过润色，原文直接入库。

## 写入权限

- **新增内容**：user 表达"记录/保存/更新到知识库"意图时才可写入。AI 自主判断归档位置和 YAML，完成后告知"已更新到知识库"。
- **修改正文**：绝对禁止。发现内容有误必须先告知 user。
- **修改 YAML**：AI 可自主维护。
- **修改 brain.json**：AI 可自主维护（加节点、加边、更新访问统计）。
- **删除文件**：禁止擅自删除，只有 user 明确要求时执行。
- **每次写入后**：自动 Git commit + push。
