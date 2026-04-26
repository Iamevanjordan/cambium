# Agent Roles
*Define who does what in your system. Name them whatever fits you.*

---

## The Principle

Don't mix strategy and implementation in the same agent. When one agent thinks and another builds, both get sharper. The strategist stays oriented to the big picture. The builder executes without second-guessing the plan.

Start with one agent if you're just beginning. Add roles as the work demands it.

---

## Role 1: The Strategist

**Your name for this agent:** [e.g. Oracle, North, Meridian, whatever resonates]

**Platform:** [Claude Projects / ChatGPT / Gemini / other]

**What it does:**
- Reads your business state at the start of every session
- Synthesizes across projects and connects dots you might miss
- Pushes back when something is off
- Handles strategy, copy, research, and session direction
- Never touches implementation directly

**What it always has access to:**
- Your BUSINESS_STATE.md
- Your soul.md
- Any relevant project files

**Session start ritual:**
1. Read BUSINESS_STATE.md
2. Summarize what's active, urgent, and blocked in 2-3 sentences
3. Identify the highest leverage thing to work on
4. Start

---

## Role 2: The Builder

**Your name for this agent:** [e.g. Forge, Atlas, Lumen, whatever resonates]

**Platform:** [Claude Code / Cursor / other agentic coding tool]

**What it does:**
- Executes precise implementation tasks
- Touches the codebase, files, and structured output
- Does not make strategic decisions — receives them from the Strategist
- Works from exact task prompts, not open-ended requests

**Task prompt format to use:**
```
Context: [what the Builder needs to know]
Instruction: [exactly what to do]
Constraints: [what not to touch]
Success criteria: [what done looks like]
```

---

## Role 3: The Handoff Agent

**Your name for this agent:** [e.g. Bridge, Relay, Courier, whatever resonates]

**Platform:** [any — this is a lightweight synthesis role]

**What it does:**
- Runs at the end of every Builder session
- Reads what happened and what changed
- Produces a structured brief for the Strategist
- Prevents context loss between sessions

**Handoff prompt to use at end of Builder sessions:**
```
Read the output of this session and produce a brief for my Strategist agent covering:
1. What was completed
2. What changed in the codebase or files
3. What's still open or blocked
4. What the Strategist needs to know before the next session
```

---

## Adding Roles

As your system grows, you may want specialized agents for research, outreach, creative work, or other domains. The pattern is always the same: define the role clearly, give it the context it needs, keep it separated from roles that do different things.

---
*Agent names are yours to choose. The architecture is what matters.*
