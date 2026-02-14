---
name: update-dashboard
description: Updates Dashboard.md with current status summary. Use this skill when asked to check status, show dashboard, or at the end of processing tasks. It counts pending items in Needs_Action, lists recent Done items, and appends a timestamped update.
version: 1.0
trigger_phrases: update dashboard, show status, check pending actions, summarize vault
---

# Update Dashboard Skill

## When to Use
Invoke this skill:
- After processing any tasks/files.
- When user says "show dashboard" or "status update".
- Periodically to keep Dashboard fresh.

## Step-by-Step Instructions
1. Count how many .md files are in /Needs_Action (pending actions).
2. List up to 3 most recent files in /Done (by filename or date if possible).
3. Read current Dashboard.md content.
4. Append or update a section "## Current Status Update" with:
   - Timestamp: {{current_date_time}}
   - Pending Actions: {{count}} in Needs_Action
   - Recent Completions: [list filenames]
   - Overall: "Vault is healthy" or "Attention needed: {{pending}} pending items"
5. If no changes needed, append: "No new activity."
6. Save the updated Dashboard.md.
7. Output a short summary of what was updated.