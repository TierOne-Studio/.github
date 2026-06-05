<div align="center">

<img src="https://github.com/TierOne-Studio.png" width="92" alt="TierOne Studio" />

# TierOne Studio

### Engineering is what humans do. Code is what tools produce.

**Code is cheap. Operators are made.**

[![Website](https://img.shields.io/badge/tierone.studio-2563eb?style=for-the-badge)](http://tierone.studio)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marianoravinale)
&nbsp;
[![Email](https://img.shields.io/badge/info@tierone.studio-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@tierone.studio)

</div>

---

## The thesis

The AI era didn't make engineering easier. It made **code** easier. Those aren't the same thing.

Anyone can ship a working MVP in a weekend now. The cost of code is approaching zero — and most companies are about to learn the hard way that code was never the moat.

> **The moat is judgment, ownership, accountability.** Deciding what's worth building and what to refuse. When to push back. How to architect, how to assemble. That's engineering, and the tools can't do it.

The people who practice it keep their heads down, ship, and refuse theater. We call them **operators**. You don't find them and you don't hire them — they're *made*. We assemble small units of operators, force-multiply them with AI, and they outperform teams ten times their size. We don't sell seats. We don't fill rosters. **We build engines.**

---

## Why we open-source

"AI as real leverage" only counts if it survives production — not a demo. The way you get there is a **harness**: the system of guardrails *around* the model.

In the sense of [Martin Fowler's *Harness Engineering*](https://martinfowler.com/articles/harness-engineering.html) — `Agent = Model + Harness` — the harness is everything that turns a raw model into something that ships like a senior engineer:

- **Guides** (feed-forward): skills, conventions, and an operating profile that steer the agent **before** it acts.
- **Sensors** (feedback): review subagents — architecture, design, QA, security — that catch problems **after**, before they reach a human.

It's how we encode an operator's standards — *the code they live by* — into the agent itself. The packages below are the **open edition of the AI Dev Harness behind our Engine.** Take it, run it, make your agents accountable to the same bar.

---

## 🤖 The harnesses

Install into a `.ruler/` directory ([ruler](https://github.com/intellectronica/ruler) fans it out to `CLAUDE.md`, `AGENTS.md`, Copilot, Cursor, …). Upgrade in place via a 3-way-merge CLI that preserves your edits. Zero runtime dependencies · MIT.

| Package | Stack | Install |
|---|---|---|
| **[llm-harness-nest](https://github.com/TierOne-Studio/llm-harness-nest)** | NestJS / Node backends | `npx @tierone/llm-harness-nest init` |
| **[llm-harness-react](https://github.com/TierOne-Studio/llm-harness-react)** | React / Vite frontends | `npx @tierone/llm-harness-react init` |

```bash
# first time — copies the harness into ./.ruler
npx @tierone/llm-harness-react init

# later — pull a newer version, merging your local edits (3-way)
npx @tierone/llm-harness-react update
```

Each ships **5 review subagents** (the sensors), a library of **engineering skills** (the guides), an opinionated **operating profile**, and an acceptance suite of **structural assertions** that keep the bar honest.

---

## The Engine Framework

How we select and assemble operators is a method, not a vibe.

- **Seven signals** we read in operators — operational thinking, learning velocity, AI fluency, ownership, accountability, the code they live by, and trajectory.
- **Four questions** we ask of every unit — composition, coverage, compounding, and coupling.

> We rebuilt a civic-tech platform to hold up at **50 calls/second**, across an entire city, **during a live vote**. That's what an assembled engine does that a roster can't.

---

<div align="center">

**This is for founders past their first build** — the product works, the team's stretched, and the next stage is asking for operators, not headcount.

If your engineering is the thing standing between you and the next stage, let's talk.

### → [tierone.studio](http://tierone.studio)

[Get the Engine Diagnostic](http://tierone.studio) · [info@tierone.studio](mailto:info@tierone.studio)

</div>
