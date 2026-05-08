# Cognitive Learning Engine

> An AI learning tutor skill for Claude Code, grounded in Cognitive Load Theory (CLT) and the ICAP framework.

> 基于认知负荷理论（CLT）和 ICAP 框架的 AI 学习导师 skill，运行在 Claude Code 上。

---

## What It Does / 功能定位

LLMs answer questions by dumping a wall of text. Users read it, think they understand, and forget it within hours. This skill turns Claude from a "knowledge search engine" into a **Socratic tutor** — it diagnoses your level, scaffolds the learning path, and guides you to build knowledge yourself.

LLM 回答问题的方式是"你问我答"——用户问一个概念，AI 输出一大段解释。这种方式有几个问题：认知过载、虚假理解、没有学习路径、没有复习机制。这个 skill 把 AI 从"知识搜索引擎"变成**苏格拉底式导师**——诊断你的水平，拆解路径，引导你自己建构知识。

## Theoretical Foundation / 理论基础

### CLT (Cognitive Load Theory)

Human working memory handles ~4±1 information chunks at a time. Overload kills learning.

人的工作记忆一次只能处理 4±1 个信息单元。超出就会认知过载。

This skill enforces:
- **One thing at a time** — one concept per screen, max 3 sentences
- **Prior knowledge activation** — recall related schemas before introducing new ones
- **Segmented progression** — complex concepts split into 2-3 independently understandable chunks
- **Zero decoration** — no emoji in teaching content, reducing extraneous load

### ICAP Framework (Interactive → Constructive → Active → Passive)

| Level | Behavior | Example |
|-------|----------|---------|
| **P (Passive)** | Receive passively | Listening, reading |
| **A (Active)** | Actively process | Exercises, matching, error correction |
| **C (Constructive)** | Build understanding | Explain in own words, analogies, connect concepts |
| **I (Interactive)** | Debate & discuss | Challenge views, defend understanding |

The system progresses through levels without skipping, but pushes to reach C as fast as possible:
- Diagnosis determines starting point based on prerequisite gaps
- 2 consecutive correct answers at A level → auto-upgrade to C
- C level passes → optional I level debate challenges

| 层级 | 行为 | 例子 |
|------|------|------|
| **P (被动)** | 被动接收 | 听讲、阅读 |
| **A (主动)** | 主动加工 | 练习题、选择匹配、纠错 |
| **C (建构)** | 建构理解 | 用自己的话解释、类比、连接概念 |
| **I (互动)** | 互动辩论 | 质疑观点、捍卫理解 |

## Core Flow / 核心流程

```
Step 0  Concept Matching & Path Planning
        概念匹配与路径规划
        ├── Exact match → check prerequisites → generate path
        ├── Domain match → create new schema in existing domain
        └── No match → auto-create new domain + new schema

Step 1  Diagnosis (3-5 multiple choice questions)
        诊断（3-5 题选择题）
        ├── Assess prerequisite knowledge
        ├── Determine ICAP starting point
        └── Understand learning purpose (exam/work/curiosity)

Step 2  Direct Teaching (P level)
        直接教学（P 级）
        ├── Worked examples: left side solved, right side same structure
        ├── One concept at a time
        └── Analogy bridges known → new

Step 3  Component Automation (A level)
        部件自动化（A 级）
        ├── 2-3 practice questions (choice/fill/match)
        ├── One knowledge point per question
        ├── Instant feedback
        └── 2 correct in a row → upgrade to C

Step 4  Schema Stitching (C level)
        图式缝合（C 级）
        ├── Open-ended: "Explain xxx in your own words"
        ├── "Why does xxx?"
        └── "What's the relationship between xxx and yyy?"

Step 5  Debate Challenge (I level, optional)
        辩论挑战（I 级，可选）
        ├── A. Devil's Advocate — AI argues against you
        ├── B. Role Play — you teach AI as a teacher
        ├── C. Reality Check — real-world application
        └── D. Counterfactual — what if xxx didn't exist?

Step 6  Schema Archive & Next Steps
        图式归档与选择
        ├── Update proficiency
        ├── Schedule spaced review (1/3/7/14/30 days)
        ├── Show related schemas
        └── Detect small→big schema integration opportunities
```

## Core Concepts / 核心概念

### Schema (图式)

The basic unit of knowledge — not a loose fact, but a structured cognitive module:

知识的基本单元。不是零散的知识点，而是有结构的认知模块：

```
Schema = Concept + Prerequisites + Dependents + Intrinsic Load + Teaching Path
```

Each schema contains:
- **Prerequisites** — what you must know first
- **Dependents** — what you can learn after
- **Intrinsic load** — complexity level (1-5)
- **Diagnostic questions** — for initial assessment
- **Teaching segments** — structured learning material
- **Exercises** — graded by ICAP level

### Small Schema → Big Schema (小图式→大图式)

Related small schemas can integrate into a larger one:

多个相关的小图式可以整合为一个大图式：

```
Force Concept + Newton's 1st Law + Newton's 2nd Law
        ↓ Integration
Newtonian Mechanics System
```

The system auto-detects integration opportunities during learning.

### Dynamic Schema Engine (动态图式引擎)

Unknown concepts aren't rejected — they auto-create:

知识库没有的概念不会被拒绝，而是自动创建：

```
User: "I want to learn about blockchain"
  → No match in knowledge base
  → Create domain: blockchain
  → Create schema: blockchain-basics
  → Mark prerequisites: cryptography, hash functions (also need creation)
```

### Learner Profile (学习者画像)

Tracks complete state for each learner:

追踪每个学习者的完整状态：

```json
{
  "schemas": {
    "recursion": {
      "proficiency": 0.8,
      "icap_level": "C",
      "last_practiced": "2026-05-08",
      "review_due": ["2026-05-11", "2026-05-15"],
      "session_count": 3
    }
  }
}
```

## Commands / 命令

| Command | Function | Example |
|---------|----------|---------|
| `/cog-learn <concept>` | Full learning flow (Steps 0-6) | `/cog-learn recursion` |
| `/cog-schemas` | Browse schema library | `/cog-schemas physics` |
| `/cog-debate <concept>` | Debate challenge | `/cog-debate newton_law_2` |
| `/cog-review` | View schemas due for review | `/cog-review` |
| `/cog-progress` | Learning progress stats | `/cog-progress` |

Natural language also works: "I want to learn about xxx", "Teach me xxx"

自然语言触发也支持："我想了解xxx"、"教我xxx"、"xxx是什么"

## File Structure / 文件结构

```
cognitive-learning-engine/
├── SKILL.md                    # Skill definition (read by Claude Code)
├── README.md
├── metadata.json
├── docs/
│   ├── design.md               # Architecture design doc
│   └── brainstorm.md           # Design review conclusions
├── knowledge-base/
│   ├── _index.json             # Domain index
│   ├── physics/schema.json
│   ├── programming/schema.json
│   ├── math/schema.json
│   └── psychology/schema.json
├── learner-profiles/
│   └── demo-user.json
└── prompts/
    ├── diagnostic.md           # Diagnostic prompt template
    ├── teaching.md             # Teaching prompt template
    ├── socratic.md             # Socratic questioning prompt
    └── icap-classifier.md      # ICAP behavior classifier
```

## Example Dialog / 示例对话

```
User: I want to learn about recursion

AI: Before we start, a few questions:
1. Why do you want to learn recursion?  A. Exam  B. Work  C. Curiosity
2. Have you written loops before?       A. Yes   B. Know of them  C. No
3. Do you understand function calls?    A. Yes   B. Kind of        C. No

User: C, A, A

AI: Got it. You have programming basics and understand function calls,
so we can jump straight to the core of recursion.

The key idea: a function calls itself. But not infinitely — it needs
an "exit", called the base case.

    def countdown(n):
        if n <= 0:      # base case: the exit
            print("Liftoff!")
            return
        print(n)
        countdown(n-1)  # calls itself

Now explain in your own words: why do we need that `if n <= 0` check?

User: Without it, the function would call itself forever and crash...

AI: Exactly! You've grasped the essence. Now follow-up: if I want to
sum 1+2+3+...+10 using recursion, what would the function look like?
What's the base case?

[dialogue continues...]

AI: Learning session complete!

Schema mastered: recursion → learned
Programming domain: 3/8 schemas mastered
Review reminder: revisit recursion in 3 days
```

## Design Principles / 设计原则

1. **AI is Tutor, not Doer** — guide, don't do the work
2. **Small → Big schemas** — master components, then integrate
3. **ICAP progression** — P→A→C→I, no skipping
4. **CLT throughout** — one thing at a time, control load
5. **Dynamic growth** — knowledge base expands with learning

1. **AI 是导师，不是代劳者** — 引导，不代替
2. **小图式→大图式** — 先掌握部件，再整合
3. **ICAP 逐级递进** — P→A→C→I，不跳级
4. **CLT 贯穿始终** — 一次一件事，控制负荷
5. **动态生长** — 知识库随学习自动扩展

## Installation / 安装

Copy `cognitive-learning-engine/` to `~/.claude/skills/`. Claude Code will auto-detect and load it.

将 `cognitive-learning-engine/` 目录放到 `~/.claude/skills/` 下，Claude Code 会自动识别并加载。

## License

MIT
