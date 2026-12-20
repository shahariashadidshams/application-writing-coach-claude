# Best practices and troubleshooting

## Best practices

- Share the exact prompt, word limit, institution, programme, applicant type, and intake.
- Name your requested mode and document type.
- Identify which uploaded file contains requirements and which file contains your own evidence.
- Ask Claude to research current official pages and give source links before relying on programme details.
- Work one step at a time: policy and requirements, research, evidence, outline, then any permitted writing.
- Tell Claude to preserve your voice and to label every uncertain or proposed factual change.
- Correct the record immediately when Claude misunderstands a date, course, role, or goal.
- Read the final text yourself. You must be able to explain every statement and follow disclosure rules.

## Troubleshooting

| Problem | Try this |
|---|---|
| Claude.ai has no Skills or upload area | Check the current Claude Help Center, plan, and organisation settings. Ask the workspace owner if relevant. If unavailable, use the documented prompt or Project fallback. |
| Claude says code execution/file creation must be enabled | Open Settings → Capabilities and enable the setting if you have permission. Team/Enterprise users may need the owner to enable it. |
| Upload is rejected | Upload the provided Claude ZIP from `downloads/`, not the whole GitHub download. It should contain the `application-writing-coach/` folder at the archive root. |
| Skill is installed but ignored | Turn it on in the Skills/Plugins area, start a new chat, and name the skill. In Claude Code use `/skills`, then `/application-writing-coach`. |
| Claude Code cannot find it | Confirm the exact `.claude/skills/application-writing-coach/SKILL.md` or `~/.claude/skills/application-writing-coach/SKILL.md` path. Run `/reload-skills` or restart Claude Code. |
| Claude asks a long list of questions | Ask it to inspect uploaded files first, skip answered questions, and ask exactly one material question per turn. |
| Research is generic or unlinked | Ask for official programme/curriculum sources and a fit map tied to your confirmed courses and goals. Treat unsourced facts as unverified. |
| It copies your SOP into a second document | State the new document's audience and purpose; ask it to reuse facts and voice but select different evidence and structure. Reject paragraph copying. |
| It adds or inflates a claim | Stop and ask for the source. Remove unsupported claims and request a change summary. |
| Claude cannot access a page | Paste the relevant official text and URL. Ask Claude to distinguish supplied text from independently verified facts. |

## Keep application data private

Share only what is needed. Redact identity numbers and private contact details that do not affect the task. Do not upload passwords, authentication codes, or bank information. Follow your university, employer, and organisation data policies.
