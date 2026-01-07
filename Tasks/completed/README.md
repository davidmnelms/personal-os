# Completed Tasks Archive

This folder contains completed tasks organized by completion month.

## Structure

```
completed/
├── 2025-12/    # Tasks completed in December 2025
├── 2026-01/    # Tasks completed in January 2026
└── ...
```

## Archival Process

Tasks are archived when you run:
```
archive completed tasks
```

This will:
- Find tasks with status `d` (done) completed >2 weeks ago
- Move them to the appropriate `YYYY-MM/` folder based on completion date
- Keep recent completions in main `Tasks/` folder for weekly reviews

## Why 2-Week Buffer?

Recent completed tasks stay in the main `Tasks/` folder so weekly reviews can easily find and summarize your accomplishments. After 2 weeks, they're archived here for long-term organization.

## Monthly Reviews

You can always browse specific months to remember what you accomplished:
- Q4 2025: Check 2025-10, 2025-11, 2025-12
- Q1 2026: Check 2026-01, 2026-02, 2026-03

---

*Last updated: 2026-01-06*
