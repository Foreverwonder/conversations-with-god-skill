<div align="center">

# 与神对话 · 全五卷蒸馏技能包

**Conversations with God — 20-skill distillation pack**

将《与神对话》全五卷蒸馏为 21 个可执行 AI skill 的知识包（20 个方法论 + 1 个全书查询入口）

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/Foreverwonder/conversations-with-god-skill)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-EF9421)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-21-7F77DD)](INDEX.md)
[![Language](https://img.shields.io/badge/Language-中文-brightgreen)](README.md)

**把一本 2000 页的灵性哲学巨著，蒸馏成 21 个可调用的方法论工具。**

</div>

---

## 这是什么？

这是用 **cangjie-skill 蒸馏流水线**，把《与神对话》全五卷（《与神对话》1–3 卷 + 《与神为友》+ 《与神合一》，尼尔·唐纳德·沃尔什 著）蒸馏成的 **21 个可执行 skill** 知识包（20 个方法论 + 1 个全书查询入口）。

它让 AI 助手能够直接运用书中的方法论来帮助你——比如用"爱 vs 怕"框架帮你做决策、帮你识别"十大幻觉"、用"状态-行动-拥有"重构你的行动次序。

### 本包的三个原则

1. **不删减、不过滤**：书中内容全量保留（`reference/` 含 1294 条原则、848 个案例的完整提取）。
2. **忠实原著**：只转述书中原意，引用均标注卷/行号，可溯源。
3. **不加外部评判**：各 skill 明确注明"不添加外部批判"；书自身的立场见 `docs/DIGEST.md` 第 7 节。

---

## 这个包的工程亮点（给 Agent 开发者看）

### 1. 21 个 skill 不是散装，是一张方法网络

skill 之间通过 `related_skills`（depends-on / contrasts-with / composes-with）互相关联：

- `cwg-love-vs-fear`（爱/怕决策过滤器）→ 依赖 `cwg-core-truths`（本体论基础）
- `cwg-ten-illusions`（十大幻觉）→ 与 `cwg-recreation`（再创造）构成"识别→重塑"闭环
- `cwg-no-victim`（没有受害者）→ 与 `cwg-cultural-story`（文化叙事）对比使用

**为什么重要**：单 skill 容易在边界问题上答偏，有依赖关系网的 skill 体系能把问题自动路由到最合适的那个。

### 2. 每个 skill 都带测试用例

每个 skill 目录含 `test-prompts.json`，内置**诱饵题**（容易误触发的边界场景），用来验证：

- 触发是否准确（该触发时触发、不该触发时不触发）
- 边界问题是否被正确转交邻 skill
- 输出是否符合"忠实原著、不评判"约束

```
示例（cwg-love-vs-fear 的测试）：
- 正常触发： "帮我用爱/怕框架分析这个决策"
- 边界转移： "为什么我总觉得我不够好" → 应转 cwg-ten-illusions
- 拒绝场景： 涉及具体医疗/法律建议 → 应明确拒绝并转介
```

### 3. 全链路可追溯

`reference/` 里的 1294 条原则、848 个案例都标注了**卷/行号**，任何结论都能溯源到原文。这不是"AI 自由发挥"，是"有据可查"。

---

## 快速开始

### 安装（30 秒）

将 `skills/` 下的 **21 个目录** 复制到你的 skill 目录：

| 平台 | 目标目录 |
|---|---|
| **WorkBuddy** | `~/.workbuddy/skills/` |
| **Claude** | `~/.claude/skills/` |
| **Cursor** | `.cursor/skills/`（项目级）或全局 skills 目录 |
| **其他 agent 平台** | 该平台约定的 skills 目录 |

每个 skill 目录包含 `SKILL.md`（方法论文档）与 `test-prompts.json`（测试用例）。宿主读取 `SKILL.md` 的 name 与 description 做路由，安装即可用。

### 使用示例

有两种使用方式：

**模式 A · 查询模式**（你提出任意问题，让 agent 去《与神对话》里找答案）：

> "《与神对话》怎么看中医？"
> "把书中所有关于死亡的说法找出来"
> "这本书对战争是什么态度？"
> → 触发 `cwg-query`，全书检索，**按卷汇总各处说法**，标注行号

**模式 B · 方法模式**（用书中方法论解决具体问题）：

直接对你的 agent 说：

| 你说 | 触发的 skill |
|---|---|
| "帮我用爱/怕框架分析这个决策" | `cwg-love-vs-fear` |
| "我总觉得不够好，配不上爱" | `cwg-ten-illusions` |
| "等我有了钱我就能快乐" | `cwg-be-do-have` |
| "我就是这样的人，改不了了" | `cwg-recreation` |
| "我怎么才能无条件地爱一个人" | `cwg-unconditional-love` |
| "为什么世界有这么多苦难，神不管吗" | `cwg-afterlife` / `cwg-no-victim` |
| "《与神对话》怎么看中医？" | `cwg-query`（全书检索·按卷汇总） |

---

## 仓库结构

```
conversations-with-god-skill/
├── README.md                 # 本文件
├── NOTICE.md                 # 版权与使用声明
├── LICENSE                   # CC BY-NC 4.0（见 NOTICE 说明）
├── skills/                   # ★ 21 个 skill（安装时复制这一层）
│   ├── cwg-query/                 全书查询：问"书怎么看 X"，按卷汇总各处说法
│   ├── cwg-core-truths/          基础本体论：你是神的一部分、我们是一体
│   ├── cwg-ten-illusions/        十大幻觉识别与化解
│   ├── cwg-cultural-story/       文化故事重构
│   ├── cwg-unity/                与神合一
│   ├── cwg-thoughts-create/      思维创造实在 · 诱发思维改写
│   ├── cwg-be-do-have/           状态-行动-拥有
│   ├── cwg-gratitude-intention/  感恩式意图设定
│   ├── cwg-recreation/           再创造 · 当下重塑
│   ├── cwg-love-vs-fear/         恐惧 vs 爱 · 决策过滤器
│   ├── cwg-eliminate-guilt-fear/ 消除愧疚与害怕
│   ├── cwg-inner-wisdom-dialogue/ 与内在智慧对话
│   ├── cwg-speaking-truth-5-levels/ 说出真相五层次
│   ├── cwg-relationship-mirror/  关系即镜子 · 第一关系
│   ├── cwg-friendship-with-god/  与神为友：对话→朋友→合一
│   ├── cwg-unconditional-love/   无条件的爱 · 不评判
│   ├── cwg-collective-consciousness/ 集体意识构建
│   ├── cwg-relativity/           相对性原理 · 化解对立
│   ├── cwg-time-is-illusion/     时间非实在 · 同时遍在
│   ├── cwg-no-victim/            没有受害者，只有创造者
│   └── cwg-afterlife/            死后自由意志 · 地狱只是经验
├── docs/                     # 阅读材料（无需安装）
│   ├── DIGEST.md             # 五卷精华长文
│   ├── INDEX.md              # skill 索引 + 关系总览
│   ├── GLOSSARY.md           # 58 条术语表
│   └── BOOK_OVERVIEW.md      # 整书理解（结构/解释/书对质疑的回应）
└── reference/                # 全量候选提取（深度追溯，无需安装）
    ├── principle.md          # 1294 条原则
    ├── case.md               # 848 个案例/比喻
    ├── framework.md          # 317 个框架单元
    ├── counter-example.md    # 39 条书中自述边界
    └── glossary.md           # 58 条术语
```

---

## 21 个 skill 一览

| 分组 | skill | 一句话 |
|---|---|---|
| 查询 | `cwg-query` | 问"书怎么看 X"，全书检索、按卷汇总各处说法 |
| 基础本体论 | `cwg-core-truths` | 你是神的一部分、我们是一体、任务是忆起 |
| 基础本体论 | `cwg-ten-illusions` | 识别并化解"需求/失败/分离…"十大幻觉 |
| 基础本体论 | `cwg-cultural-story` | 识别并改写世代相传的集体叙事 |
| 基础本体论 | `cwg-unity` | 认可"我们是一体"，在人间经验天堂 |
| 创造机制 | `cwg-thoughts-create` | 思维/话语/行动创造实在，"我…"宣言 |
| 创造机制 | `cwg-be-do-have` | 先处于状态，再行动，后拥有 |
| 创造机制 | `cwg-gratitude-intention` | 预先感谢的宣告式意图 |
| 创造机制 | `cwg-recreation` | 每个此刻重新选择身份 |
| 内在觉察 | `cwg-love-vs-fear` | 所有动机仅爱/怕两极，用作决策过滤器 |
| 内在觉察 | `cwg-eliminate-guilt-fear` | 以觉悟替代愧疚、以谨慎替代害怕 |
| 内在觉察 | `cwg-inner-wisdom-dialogue` | 笔录问答，与内在智慧对话 |
| 内在觉察 | `cwg-speaking-truth-5-levels` | 由内而外的诚实阶梯 |
| 关系 | `cwg-relationship-mirror` | 关系是镜子，第一关系是与自我 |
| 关系 | `cwg-friendship-with-god` | 对话→朋友→合一 |
| 关系 | `cwg-unconditional-love` | 以"现在爱会怎么做"为行为准则 |
| 集体与宇宙 | `cwg-collective-consciousness` | 集体意识创造宏观实在 |
| 集体与宇宙 | `cwg-relativity` | 对立物互相定义，化解二元对立 |
| 集体与宇宙 | `cwg-time-is-illusion` | 时间非实在，一切并存于此时 |
| 集体与宇宙 | `cwg-no-victim` | 没有受害者，只有创造者 |
| 集体与宇宙 | `cwg-afterlife` | 死后自由意志延续，地狱只是经验 |

---

## 深入阅读

- 📖 **想读精华**：`docs/DIGEST.md` —— 五卷忠实浓缩长文，独立可读。
- 🔤 **想查术语**：`docs/GLOSSARY.md` —— 58 条术语，含原文摘引与行号。
- 🗺️ **想看全貌**：`docs/BOOK_OVERVIEW.md` —— 整书结构、解释与书对质疑的回应。
- 🔬 **想追原文**：`reference/` —— 全量候选提取，任何一句话都能溯源到卷/行号。

---

## 常见问题 (FAQ)

**Q：这是宗教内容吗？**
书是灵性哲学题材；本包按用户约定只忠实转述书的内容、不做评判。它是"方法论与认知框架"的整理，是否采用由使用者自行决定。

**Q：为什么 skill 描述里写"不调用：交 cwg-xxx"？**
这是路由信号。20 个 skill 边界有重叠时，description 里的负向信号保证问题被导向最合适的那个，避免误触发。

**Q：可以用在非中文的 agent 上吗？**
可以。skill 的核心机制（trigger 信号）对英文提问同样有效，RIA++ 结构本身与语言无关。

**Q：能重新蒸馏这本书吗？**
可以。用 cangjie-skill 流水线 + 正版原书文本即可复现；`reference/` 与 `docs/BOOK_OVERVIEW.md` 可作为种子材料。

---

## 版权与许可

- 原著《与神对话》版权归作者与出版社所有，**本仓库不包含原著全文**。
- 包内原文摘录均为 ≤150 字片段引用（合理使用范畴），并标注卷/行号。
- 本仓库内容以 **CC BY-NC 4.0** 协议发布（详见 `LICENSE` 与 `NOTICE.md`）。
- 请通过正规渠道获取原著阅读。

---

**愿你忆起：你本是光。✨**
