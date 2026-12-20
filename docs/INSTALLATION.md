# Install and verify in Claude

Claude.ai and Claude Code use different installation routes. Follow only the route for the Claude product you use. Menu labels can change, so consult the official pages in [References](REFERENCES.md) if your screen differs.

## What you need

- A Claude account or Claude Code installation.
- The Application Writing Coach ZIP or repository files.
- For Claude.ai, access to Skills and the required code execution/file creation capability. Availability can depend on plan and workspace settings.

## Option A: Claude.ai (web or desktop)

1. Open the repository on GitHub and select **Code → Download ZIP**, or download [`application-writing-coach-claude.zip`](../downloads/application-writing-coach-claude.zip) directly.
2. Sign in to Claude. Open **Settings → Capabilities** and enable **Code execution and file creation** (the exact label may vary). If this switch is unavailable on a Team or Enterprise workspace, ask its owner or administrator.
3. Open **Plugins → Add → Upload plugin**. Some accounts may still show a **Customize → Skills → + Create skill → Upload a skill** path. Use the upload route available in your account.
4. Select the included skill ZIP. Do not upload the full repository ZIP. The supplied archive has `application-writing-coach/` at its root, with `SKILL.md` and support folders inside.
5. Wait for Claude to finish installing. Find **Application Writing Coach** and switch it on.
6. Start a new conversation and complete the safe verification below.

```mermaid
flowchart TD
  A[Download Claude skill ZIP] --> B[Enable code execution and file creation]
  B --> C[Plugins: Add: Upload plugin]
  C --> D[Choose ZIP and wait for installation]
  D --> E[Turn on Application Writing Coach]
  E --> F[Verify in a new conversation]
```

### If you cannot see Skills or upload

Your plan or organisation may not have the feature enabled. Check Claude's current Help Center instructions and ask your workspace owner when applicable. Do not disable security controls to force installation. If you cannot install a native skill, open `skill/application-writing-coach/SKILL.md` and paste its relevant instructions into a Claude Project or conversation, then attach only the references needed for the task. This fallback does not make Claude automatically read a local directory.

## Option B: Claude Code

Claude Code reads skills from a directory containing `SKILL.md`.

### Install for one project

1. Open your coding project folder.
2. Create this folder path at the project root if it does not exist: `.claude/skills/application-writing-coach/`.
3. Copy all files and folders from this repository's `skill/application-writing-coach/` into that destination. Keep the `references/` and `workflows/` folders together with `SKILL.md`.
4. Start Claude Code in the project, or run `/reload-skills` if the session was already open.
5. Type `/skills` to confirm that `application-writing-coach` is listed.

### Install for your user account

Copy the same skill folder to `~/.claude/skills/application-writing-coach/` (Windows: `%USERPROFILE%\.claude\skills\application-writing-coach\`). This makes it available across projects for your user account.

The folder structure should look like this:

```text
your-project/
└── .claude/
    └── skills/
        └── application-writing-coach/
            ├── SKILL.md
            ├── references/
            └── workflows/
```

## Verify the installation

### In Claude.ai

With the skill switched on, start a new chat and ask:

> Use Application Writing Coach. Without using personal information or writing an application document, explain the five modes: review, rewrite, write new, adapt for another university/programme, and change major/programme. Ask me one question to identify the mode I need.

It should name the five modes and ask one brief question. If it does not, check the skill toggle and start a new conversation.

### In Claude Code

Type `/skills`. If listed, invoke `/application-writing-coach` and give the same safe test request. Claude Code should identify the workflow without drafting or inventing a profile. If the skill is missing, check the folder path and filename, then run `/reload-skills` or restart Claude Code. A supported current version may also provide `claude plugin validate .claude/skills`; use it only if that command exists in your installed version.

## Use the provided ZIP

The Claude.ai archive is a plugin upload package. It is not the same thing as a Claude Code project folder. For Claude Code, copy the contents of `skill/application-writing-coach/` to the `.claude/skills/application-writing-coach/` path.
