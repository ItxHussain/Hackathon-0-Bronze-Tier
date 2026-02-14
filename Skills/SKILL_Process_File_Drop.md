---
name: process-file-drop
description: Handles file drop items created by filesystem watcher in /Needs_Action. Use this skill when there are .md files in Needs_Action with type: file_drop. It reads metadata, adds processed note, updates Dashboard.md with recent activity, and moves files to /Done.
version: 1.0
trigger_phrases: process file drops, handle needs_action files, process watcher items
---

# Process File Drop Skill

## When to Use
Invoke this skill automatically whenever you see files in /Needs_Action folder that were created by the watcher (look for type: file_drop in frontmatter).

## Step-by-Step Instructions
1. List all .md files in /Needs_Action.
2. For each file:
   - Read its content.
   - If frontmatter has type: file_drop, extract original_name and size.
   - Append this note at the bottom of the .md file:  
     Processed by AI Employee on {{current_date_time}} (use current date/time).
   - Append to Dashboard.md (create "## Recent Activity" section if missing):  
     - Processed file: {{original_name}} (size: {{size}}) at {{current_date_time}}
3. Move the original file (if any) and this .md metadata file to /Done folder automatically.
4. If error (e.g. file not found), log to a new line in Dashboard.md: "Error processing [filename]: [brief reason]".
5. After all files processed, output: "File drop processing complete. Check Dashboard.md and /Done."