# Application portfolio tracker

Use one row per opportunity and keep private application folders outside the public repository. The root `.gitignore` excludes `/my-applications/`, `/private-applications/`, and `/student-data/`; verify the actual path before storing files because `.gitignore` does not protect files already tracked.

| Opportunity / institution | Cycle and deadline (include time zone) | Exact documents required | AI policy / disclosure status | Document versions | Requirements / facts still open | Status: researching / preparing / ready for applicant review / submitted / decision | Next action and owner |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |

## Suggested private folder layout

```text
my-applications/
├── University-A/
│   ├── application-brief.md
│   ├── requirements.md
│   ├── sop-original.md
│   ├── sop-revised.md
│   └── review-report.md
├── University-B/
│   ├── application-brief.md
│   ├── requirements.md
│   └── motivation-letter.md
└── Scholarship-C/
    ├── scholarship-brief.md
    ├── selection-criteria.md
    └── review-report.md
```

Use explicit filenames/versions, avoid storing unnecessary identifiers, and keep portal credentials out of these folders. The assistant may track deadlines and documents; it must not submit applications or change their status to submitted without explicit user action and verification.
