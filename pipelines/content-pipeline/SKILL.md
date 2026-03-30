---
name: wechat-article
description: Multi-agent content production pipeline. User provides title, thesis, and draft fragments; AI orchestrates outline generation (3 parallel writers + 2 judges), writing prompt generation, QA with auto-fix, and title optimization.
---

# 公众号文章生产 Pipeline

触发后按以下步骤全自动执行。仅在标注 **[CHECKPOINT]** 的节点暂停等待 user。

```
Step 0    采集输入              主 agent              → input.md
Step 0.5  论点理解验证          主 agent + user 确认   → 理解无误后继续
Step 1    大纲生成              3 writer + 2 judge    → outline-final.md
Step 2  大纲审核 [CHECKPOINT]  user 拍板             → 确认/修改大纲
Step 3  初稿撰写              主agent出prompt → user与外部AI协作 → 贴回终稿
Step 4  质检 + 标题生成        1 QA + 1 title(并行)  → final.md + titles.md
Step 5  终稿审核 [CHECKPOINT]  user 选标题 + 审终稿   → 交付
```

user 全程动手 4 次：Step 0.5 确认理解，Step 2 审大纲，Step 3 写稿，Step 5 选标题 + 批终稿。

---

## Step 0: 采集输入

user 提供 3 要素：
1. **文章标题**（初步方向，Step 4 会优化）
2. **文章主旨**（核心论点/价值）
3. **草稿片段**（user 自己写的段落，必填）

**草稿模式判定（Step 0 主 agent 判断，写入 input.md）：**
- **锁定模式**：user 的草稿已经凝练完成，措辞精准、节奏到位。writer 一字不改原文，只做段落间拼接和必要的过渡衔接。触发信号：user 明确说"锁定/不要改我的文字/按我写的来"。
- **润色模式**：user 给的是散碎想法和未凝练的片段，核心观点和判断不动，但连接、过渡、语序、重复精炼可以大改。触发信号：user 说"帮我润色/你来连接/没凝练完"，或草稿明显是口语化碎片、段落间缺乏衔接。
- 默认：如果 user 没有明确指定，主 agent 根据草稿的完成度判断，并在 input.md 中标注所选模式和理由，Step 2 大纲审核时呈现给 user 确认。

执行：
1. 在 `<project-root>/pipeline-runs/` 下创建目录：`YYYY-MM-DD-{主题关键词}/`
2. 将 3 要素结构化写入 `input.md`
3. 自动进入 Step 0.5

---

## Step 0.5: 论点理解验证

在进入 Step 1 大纲生成之前，主 agent 必须先用自己的话向 user 复述以下内容：

1. **核心论点**：这篇文章要证明什么？（用一句话说清楚）
2. **认知转变**：读者读之前认为什么？读完后应该认为什么？
3. **关键概念理解**：列出文章中的 2-3 个关键概念，用自己的话解释每个概念的含义（不是复制 user 的原话，而是证明自己真的理解了）
4. **因果逻辑**：用缩进箭头格式画出全文的因果链，每行一个推导步骤，逐级缩进，例如：
   ```
   A
     → B
       → C
         → D
   ```
   这个格式 user 确认过最直观，涉及逻辑链输出时统一使用。

user 确认理解无误后，主 agent 将确认后的理解（核心论点、认知转变、因果链）追加写入 `input.md`，然后自动进入 Step 1。如果 user 纠正了理解偏差，主 agent 修正后再次复述，直到确认通过。

**为什么需要这一步**：如果 AI 对核心论点的理解有偏差，Step 1 的 3 个 writer 全部会写出方向错误的大纲，judge 评审也无法纠正方向性错误。理解验证的成本极低（1 轮对话），但能避免整个 Step 1 重跑。

---

## Step 1: 大纲生成

### 1.1 并行写作（3 个 writer agent）

用 Agent tool 同时启动 3 个 sub-agent。每个 agent 接收完全相同的输入，各自写出最优大纲：

**每个 writer 的输入：**
- `input.md` 全文
- `references/style-guide.md` 的「一、表达原则」「二、结构规范」「四、禁用清单」

**关键约束（写入每个 writer 的 prompt）：**
- 你的任务不是整理 user 的素材，而是在 user 的素材基础上构建论证框架。先设计全文的论证逻辑链，再把 user 的片段映射进去；识别片段之间的逻辑缺口——读者从 A 到 B 需要哪些中间推理步骤？
- 不得直接以 user 的草稿片段顺序作为大纲结构——必须先建立论证逻辑，再把片段映射进去
- 必须设计逻辑链：每层的结论是下一层的前提（"上一层的所以 = 下一层的因为"）
- 必须对隐喻骨架做显式决策：要么设计一组隐喻统领全文并说明理由，要么论证为什么不需要隐喻骨架
- 输出前逐项对照 `references/style-guide.md`「二、结构规范」检查结构合规性，未通过不得输出

**输出格式（严格执行）：**
1. **全文逻辑链路图**（缩进箭头格式，展示因果递进）
2. **隐喻骨架决策**（用还是不用，一句话理由）
3. **章节结构**：每章只写两项——
   - **章节标题**（用具体画面命名）
   - **一句话论点**：本章要证明什么
4. **素材映射表**：哪些草稿片段 / 知识库素材对应哪个章节（确保没有遗漏，但不规定怎么用）

主 agent 收到 3 份大纲后，存为 `outline-1.md` / `outline-2.md` / `outline-3.md`。

### 1.2 并行评审（2 个 judge agent）

启动 2 个 judge sub-agent，各自独立对 3 份大纲打分。

**每个 judge 的输入：** 3 份大纲 + `input.md` + `references/review-checklist.md`「一、主观评分 > Step 1 大纲评分」

**评分维度和评分标尺：** 详见 `references/review-checklist.md`「一、主观评分 > Step 1 大纲评分」（4 维度，各 1-5 分，总分 /20）。

**输出格式：** 每份大纲的 4 个维度分数 + 一句话总评。

### 1.3 决策

取 2 个 judge 的平均分。如果两个 judge 总分差 ≥4，不取平均，展示两份评分的维度对比交 user 裁决。决策阈值详见 `references/review-checklist.md`「决策阈值 > Step 1 大纲」。

- **绿灯**（最高分 > 16）：自动选最高分，存为 `outline-final.md`，不展示评分
- **黄灯**（最高分 ≥ 12 且 ≤ 16）：自动选最高分，存为 `outline-final.md`，但向 user 展示评分摘要供参考
- **红灯**（最高分 < 12）：呈现 3 份大纲 + 评分给 user，提供三个选项：
  - 调整输入（修改主旨/补充草稿）→ 重跑 Step 1
  - 给方向（"第二段应该讲 XXX"）→ 将 user 的方向指示追加到 input.md，重跑 Step 1 完整流程（3 writer + 2 judge）
  - 终止（这个选题不适合自动化）

主 agent 写入 `context-notes.md`，格式如下，此文件随大纲传递给后续步骤：

```
## Step 1 大纲决策
- 选定：outline-X.md（均分 XX）
- 理由：一句话
- Judge 关键评语：摘录
```

---

## Step 2: 大纲审核 [CHECKPOINT 1]

向 user 呈现 `outline-final.md` 的内容（逻辑链路图 + 章节标题与论点 + 素材映射），加上评分摘要。大纲本身就是精简的，直接展示即可。

user 操作：
- **确认** → 进入 Step 3
- **修改** + 具体意见 → 主 agent 修改 `outline-final.md`。如果是结构性变化（增删章节、改论证顺序），修改后主 agent 自检逻辑完整性，再呈现给 user 二次确认。措辞微调则直接继续。
- **否决** → 回到 Step 1 重跑，或终止

---

## Step 3: 初稿撰写（user 与外部 AI 协作）

### 3.1 生成写作提示词

Step 2 大纲确认后，主 agent 自动生成 `gemini-prompt.md`，存入 pipeline-runs 目录。这是一份**完整的、自包含的提示词文档**，user 直接复制到外部 AI 即可开始写作。

**文档包含（按顺序）：**
1. 任务说明（草稿模式、目标字数、输出要求、"宁短勿长"精炼度约束）
2. 因果链（核心论点 + 逻辑链路图 + 章节顺序，从 `outline-final.md` 提取。只给逻辑方向，不规定每节写什么内容）
3. 写作规则（从 `references/style-guide.md` 提取：表达原则、结构规范、视觉排版、禁用清单）
4. 草稿片段（从 `input.md`）

**维护规则：**
- 静态部分（写作规则）：`style-guide.md` 更新时，下次生成的 gemini-prompt.md 自动同步
- 动态部分（大纲、片段）：每篇文章重新填入

### 3.2 user 与外部 AI 协作写稿

user 将 `gemini-prompt.md` 复制到 Gemini（或其他模型），自行控制迭代次数和修改方向。

### 3.3 回收终稿

user 将最终版贴回给主 agent。主 agent 存为 `draft-final.md`，直接进入 Step 4（QA + 标题生成）。

---

## Step 4: 质检 + 标题生成（并行）

两个 agent 同时启动：

### QA Agent

**输入：** `draft-final.md` + `references/review-checklist.md` + `references/style-guide.md`

**职责：只做机械检查 + AUTO-FIX，不做主观评价、不做超出 checklist 的修改。**

检查项分三类（详见 `references/review-checklist.md`「二、质量检查清单」）：
- **AUTO-FIX**（自动修复）：禁用词替换、禁用句式重写、段落超长拆分、人称纠正、括号注释删除
- **AUTO-CHECK**（自动检查）：密度缓冲、行动建议、插图占位、类比存在性
- **FLAG**（标记交 user）：布道腔特征词扫描，命中段落标黄

**输出：** `final.md`（检查修正后终稿）+ `qa-report.md`（检查报告）

**QA 决策：**
- 绿灯 / 黄灯（自动修复后）→ 等 title agent 完成，一起进 Step 5
- 红灯（重大问题）→ 主 agent 派 1 个 writer（输入：`final.md` + `qa-report.md` + `references/style-guide.md`）针对 QA 问题清单做定向修复 → 回到 QA 复检。**不回退到 Step 3 全重跑。**

### Title Agent

**输入：** `draft-final.md` + `input.md`（获取 user 的标题方向偏好）+ `references/style-guide.md`「四、禁用清单」

**职责：** 基于完整初稿内容，参考 user 的初始标题方向，一次生成 10 个候选标题，自行评分排序。标题不得包含禁用词或禁用句式。

**评分维度：**
- 信息量（读者能预判文章内容）
- 好奇心缺口（让人想点进来）
- 与正文匹配度
- 长度（15-30 字，不合规直接淘汰）
- 非标题党

**输出：** `titles.md`（Top 3 + 每个的评分和理由）

---

## Step 5: 终稿审核 [CHECKPOINT 2]

向 user 呈现：
- `final.md` 全文
- `titles.md`（Top 3 标题候选 + 理由）
- `qa-report.md` 摘要

user 操作：
- **approve** + 选标题（或自己改标题、或要求重新生成标题）→ 主 agent 将标题写入 final.md 顶部 → **交付完成**。user 复制 final.md 内容到微信编辑器发布。
- **revise** + 具体修改点 → 主 agent 按意见修改 final.md → 重跑 Step 4 QA 复检 → 回到 Step 5
- **reject** + 指定回退步骤 → 回到指定 Step

---

## 回退与修改机制汇总

| 触发场景 | 处理方式 |
|---------|---------|
| Step 1 红灯 | user 三选一：调整输入/给方向（追加到 input，重跑完整 Step 1）/终止 |
| Step 2 user 修改大纲 | 主 agent 改 outline → 结构性变化需二次确认 |
| Step 4 QA 红灯 | 派 1 writer 定向修复 → 复检（不回退 Step 3） |
| Step 5 revise | 主 agent 改 final.md → Step 4 QA 复检 → Step 5 |
| Step 5 reject | 回退到 user 指定的 Step |

---

## 文件结构

```
content-ops/pipeline-runs/YYYY-MM-DD-{关键词}/
├── input.md              ← Step 0
├── outline-1/2/3.md      ← Step 1 三份大纲
├── outline-final.md      ← Step 1 定稿
├── context-notes.md      ← Step 1/3 决策上下文
├── gemini-prompt.md      ← Step 3：user 复制到外部 AI 的写作提示词
├── draft-final.md        ← Step 3：user 贴回的终稿
├── titles.md             ← Step 4 标题候选
├── final.md              ← Step 4 终稿（user 复制这个）
└── qa-report.md          ← Step 4 质检报告
```

---

## 参考资料加载规则

| 文件 | 加载者 | 加载时机 |
|------|--------|---------|
| `references/style-guide.md`（「一、表达原则」「二、结构规范」「四、禁用清单」） | Step 1 writers | 生成大纲时 |
| `references/style-guide.md`（全文） | Step 3 gemini-prompt 生成, Step 4 QA | 生成写作提示词、质检时 |
| `references/review-checklist.md`（「一、主观评分」部分） | Step 1 judges | 评审打分时 |
| `references/review-checklist.md`（「二、质量检查清单」） | Step 4 QA | 质检时（仅机械检查项） |
| `input.md` + `references/style-guide.md`「四、禁用清单」 | Step 4 Title agent | 标题生成时 |

---

