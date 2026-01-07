# Tasks

Your personal task files live here. Each task is a markdown file with YAML frontmatter.

> This directory is gitignored—your tasks stay private and local.

---

## Quick Reference

| Field | Values |
|-------|--------|
| **priority** | `P0` (today) · `P1` (this week) · `P2` (scheduled) · `P3` (someday) |
| **status** | `n` (not started) · `s` (started) · `b` (blocked) · `d` (done) |
| **category** | `technical` · `outreach` · `research` · `writing` · `admin` · `personal` · `other` |

---

## Creating Tasks

Tasks are created automatically when you say "process my backlog" to your AI assistant.

You can also create them manually—see [`examples/example_files/example_task.md`](../examples/example_files/example_task.md) for the full template.

---

## Archiving Completed Tasks

Completed tasks stay in this folder for ~2 weeks after completion (for easy weekly reviews), then get archived to `completed/YYYY-MM/` by month.

To archive old completed tasks, just say:
```
archive completed tasks
```

See [`completed/README.md`](completed/README.md) for details.
