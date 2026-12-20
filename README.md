# Application Writing Coach for Claude

An interactive, evidence-led assistant for Statements of Purpose (SOPs), motivation letters, and cover letters. This repository contains the complete Claude skill and beginner guides written specifically for Claude.ai and Claude Code.

## Start here

1. Read [Installation and verification](docs/INSTALLATION.md).
2. For Claude.ai, upload [`downloads/application-writing-coach-claude.zip`](downloads/application-writing-coach-claude.zip) in the Skills/Plugins area and turn the skill on.
3. For Claude Code, copy `.claude/skills/application-writing-coach/` into your project or personal skills folder.
4. Follow [Getting started](docs/GETTING_STARTED.md), then use a prompt from [Prompt examples](docs/PROMPTS.md).

```mermaid
flowchart LR
  A[Download repository] --> B{Where will you use Claude?}
  B -->|Claude.ai| C[Upload the included plugin ZIP]
  B -->|Claude Code| D[Copy to .claude/skills]
  C --> E[Turn on and verify]
  D --> F[Run /skills and verify]
  E --> G[Choose a document workflow]
  F --> G
```

## What the skill helps with

- Reviewing an existing application document without rewriting it immediately.
- Rewriting with better organisation, clarity, and flow while retaining the student's confirmed facts and voice.
- Preparing new SOPs, motivation letters, and cover letters when the target's AI-use policy allows the requested help.
- Adapting an existing document to another university or programme, based on verified official information.
- Reassessing fit when the intended discipline or programme changes.
- Using an existing SOP as the main source for a distinct motivation letter or cover letter while keeping factual and stylistic consistency.

Claude should ask only for information that remains material and unknown. It must check the exact application's AI-use policy, use official sources for programme claims, and never invent personal facts.

## Repository contents

- [`skill/application-writing-coach/`](skill/application-writing-coach/) — the full Claude skill, with `SKILL.md`, references, research notes, and workflows.
- [`downloads/`](downloads/) — ZIP ready for the Claude.ai upload flow.
- [`docs/`](docs/) — beginner installation, usage, prompts, research, and troubleshooting guides.
- [`.gitignore`](.gitignore) — helps prevent common private application folders and credentials from being added accidentally.

## Licence

MIT. See [LICENSE](LICENSE). Check the institution's or scholarship provider's current AI-use and disclosure policy before using AI on application materials.
