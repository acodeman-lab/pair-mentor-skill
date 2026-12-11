# Pair Mentor (`pair-mentor`)

A Socratic pair-programming [Agent Skill](https://agentskills.io) built for experienced engineers who want to collaborate with AI coding agents (**Claude Code**, **Command Code**, Cursor, Copilot, etc.) **without cognitive offloading, unsolicited file edits, or runaway token burn**.

Instead of dumping 300 lines of code or scanning your entire repository, `pair-mentor` keeps you in the driver's seat in your IDE—comparing architectural trade-offs, giving concise hints, auditing diffs for subtle concurrency/consistency bugs, and debating alternatives.

---

## Why Use This Skill?

* **Prevents Skill Erosion:** Keeps your recall sharp by guiding design and edge cases without spoiling the implementation.
* **Protects Your Token Budget:** Enforces zero blind repository sweeps—reads only the files or `#Lstart-Lend` ranges you explicitly attach, and loads stack checklists (`references/stack-rubrics.md`) only when relevant.
* **Four Explicit Collaboration Modes:** Switch seamlessly between pre-code design, IDE-first navigation, micro-slice driving, and Socratic diff reviews.

---

## Repository Structure

```text
pair-mentor-skill/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── pair-mentor/
        ├── SKILL.md
        └── references/
            └── stack-rubrics.md
```

---

## Installation

### 1. Command Code (`cmd`)
Install globally from your GitHub repository:
```bash
cmd skills add <your-github-username>/<your-repo-name> --global
```

### 2. Claude Code (`claude`)
Install via GitHub CLI:
```bash
gh skill install <your-github-username>/<your-repo-name> --agent claude-code
```

Or install manually from a local clone and share across both agents:
```bash
mkdir -p ~/.agents/skills ~/.claude/skills
cp -r skills/pair-mentor ~/.agents/skills/pair-mentor
ln -s ~/.agents/skills/pair-mentor ~/.claude/skills/pair-mentor
```

---

## Usage Modes

Invoke `/pair-mentor` in your terminal or IDE panel (recommended with **Plan Mode** enabled in VS Code / Windsurf so the agent stays read-only while you code):

| Mode | Command Example | Behavior |
| :--- | :--- | :--- |
| **`design`** | `/pair-mentor design` *"How should we model idempotent order reservations in DynamoDB?"* | Restates edge cases, compares 2–3 architectural options with trade-offs, asks clarifying questions, and stops before writing code. |
| **`build`** *(Default)* | `/pair-mentor` *"Looking at `@src/orders/handler.ts#L20-L45`, how does DynamoDB report which item failed in a transaction?"* | Explains the underlying mechanism, flags one common trap, gives a <8-line structural hint, and asks 1 forward-looking question. |
| **`driver`** | `/pair-mentor driver` *"Write only the Zod schema and transaction builder slice."* | Writes a single micro-slice (40–60 lines max), explains *why* that pattern was chosen, and pauses for your review. |
| **`review`** | `/pair-mentor review` *"Audit my highlighted diff `@src/agents/graph.ts#L10-L85`"* | Highlights strengths and raises targeted Socratic audit questions on concurrency, memory, and failure modes without rewriting your code. |
