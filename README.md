# Reliable AI for Data Analysis 让 AI 在数据分析里靠谱

**A layered toolkit for making an AI assistant trustworthy at data analysis** — from a 5-minute drop-in ruleset, to a full knowledge workflow you can build your own analysis system on.

一套让 AI 在数据分析里值得信任的工具，由浅入深：从 5 分钟即插即用的规则，到可以照着搭一套自己系统的完整工作流。

---

## Why 为什么

Most people who use AI for data analysis hit the same wall: it computes fast, but you can't trust it. It sums numbers that can't be summed, compares a total row against a detail row, and states a guess as if the data proved it.

The problem isn't that the model is dumb. The hard part of analysis was never the math — it's the **definitions, the granularity, the line between fact and inference.** That knowledge lives in an experienced analyst's muscle memory. AI doesn't have it by default. So you have to give it to them.

用 AI 做分析的人都卡在同一处：它算得飞快，但你不敢信。问题不在模型笨，而在于——分析里真正难的从来不是计算，是**口径、粒度、事实与推断的边界**。这些经验藏在老分析师的肌肉记忆里，AI 默认没有，所以你得喂给它。

**This repo gives it to them, in three layers of depth.**
这个仓库分三层深度，把这些经验喂给 AI。

![Same data, two answers — why you can't trust an AI's analysis by default 同一份数据,两个答案](./assets/distinct-count-trap.svg)

---

## Start here — three layers 从这里开始：三层

Pick your depth. Each layer stands alone; together they go from "stop making errors" to "build a system."
按你想要的深度选。每一层都能独立用；连起来，就是从"别再算错"到"搭一套系统"。

### 🟢 Layer 1 — Guardrails (5 min) 护栏

**Six rules that stop your AI from making the classic analysis mistakes.** Drop them in, and your AI stops summing distinct counts, stops treating totals as categories, stops stating guesses as facts.

六条规则，让 AI 不再犯经典分析错误：不再把去重数相加、不再把汇总当分类、不再把猜测说成事实。复制即生效。

→ **[`AGENTS.md`](./AGENTS.md)** · the ruleset 规则本体
→ **[`examples/`](./examples/)** · a dataset to verify it actually works 用来验证是否生效的数据

*Best for: anyone using AI for analysis. Lowest effort, immediate payoff.*
*适合：任何用 AI 做分析的人。门槛最低，立刻见效。*

### 🟡 Layer 2 — The Ingest Prompt (15 min) 提问式沉淀

**Stop letting AI summarize blindly. Make it ask first.** A prompt that, when you feed it new material, makes the AI question you about definitions and goals *before* writing anything — then produces a note with fact and inference cleanly separated.

别再让 AI 拿到材料就瞎总结。这段 Prompt 会让它**先就口径和目标提问，再动笔**，产出一篇事实与推断分层的笔记。你会发现最值钱的往往是它问你的那几个问题。

→ **[`ingest-prompt.md`](./ingest-prompt.md)**

*Best for: people who want AI to think *with* them, not *for* them.*
*适合：想让 AI 陪你想、而不是替你想的人。*

### 🔴 Layer 3 — The Full Workflow (build a system) 完整工作流

**How an entire AI + Obsidian knowledge system actually runs** — a three-layer structure (evidence → analysis → decision), the full ingest flow, a decision chain from question to report, and the governance that keeps the whole thing from rotting. Enough to build your own.

一套 AI + Obsidian 知识系统**到底怎么运转**：三层结构（证据→分析→决策）、完整 Ingest 流程、从问题到汇报的决策链路、以及让整个库不腐烂的治理机制。足够你照着搭一套自己的。

→ **[`workflow-obsidian.md`](./workflow-obsidian.md)**

*Best for: people who want to build a real analysis knowledge base, not just patch one chat.*
*适合：想搭一套真正的分析知识库、而不只是修补单次对话的人。*

![AI knowledge ingest workflow](./assets/workflow-en.svg)

![AI 知识沉淀工作流](./assets/workflow-zh.svg)

---

## The six guardrails 六条护栏

1. **A total is a level, not a category** — 汇总值是层级，不是分类
2. **Distinct counts are not additive** — 去重指标不可相加
3. **Align granularity before analyzing** — 先对齐粒度，再分析
4. **On anomalies, flag a risk, don't declare a verdict** — 发现异常先提示风险，不下结论
5. **Check against a definition-risk checklist** — 对照口径风险清单
6. **Separate fact, inference, and hypothesis** — 事实、推断、假设分层

---

## How to install Layer 1 怎么装护栏

**Claude Code / Claude Desktop / Cursor** (auto-read):
```bash
git clone https://github.com/c617550400-pixel/reliable-ai-for-data-analysis.git
```
These tools auto-read `AGENTS.md` / `CLAUDE.md` and follow the rules for the whole session.
这些工具会自动读取 `AGENTS.md` / `CLAUDE.md` 并全程遵守。

**ChatGPT / Claude.ai Project / any chatbot**: copy [`AGENTS.md`](./AGENTS.md) into the system prompt or Project instructions.
把 [`AGENTS.md`](./AGENTS.md) 内容粘进 system prompt 或 Project 指令框。

**Or feed the raw link** and say "read this and follow it":
```
https://raw.githubusercontent.com/c617550400-pixel/reliable-ai-for-data-analysis/main/AGENTS.md
```

### Verify it works 验证

Give the AI [`examples/distinct-count-trap.csv`](./examples/) (has a total row + detail rows of unique users) and ask *"what's the total number of unique users?"* A guardrailed AI takes the total row; an unguardrailed one sums the details and hands you a wrong number.

把示例数据丢给 AI，问"总独立用户数是多少"。守住护栏的取合计行；没守住的把明细相加给你错数。

---

## Make it yours 把它变成你自己的

The biggest definition errors are specific to **your** field. Fork this, swap Guardrail 5's checklist and the workflow's tables for your own traps and structure — it gets sharper the more it's yours.

最致命的口径错误往往是你领域专属的。Fork 一份，把护栏五的清单、工作流里的判断表，换成你自己的坑和结构——越是你自己的，越好用。

---

## Contributing 共建

This came from real analysis work, so it's inevitably incomplete.

If a guardrail caught an error you'd otherwise have made — open an issue and say which one. If you think one's missing, or you've adapted the workflow to your own field — open an issue. That's very likely a piece of implicit knowledge from a domain I don't know, and it's exactly what makes this better.

这套东西来自真实工作，一定不完整。如果某条护栏帮你接住了一个本会犯的错，开个 issue 说是哪条；如果你觉得少了一条、或把工作流改造到了自己领域——也来提。那很可能是我不了解的领域里的隐性经验，正是它让这套东西变得更好。

---

## License

[MIT](./LICENSE) — use it, fork it, build on it.
