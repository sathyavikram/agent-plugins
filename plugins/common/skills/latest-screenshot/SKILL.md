---
name: latest-screenshot
description: Use when the user asks to look at, inspect, or debug using their latest screenshot. Finds the most recent screenshot from the screenshots folder and reads it.
---

# Skill: Latest Screenshot

Use this skill when the user refers to their latest screenshot (e.g., "look at my screenshot", "check the latest screenshot", `/latest-screenshot`).

## Workflow

1. **Resolve the screenshots folder**:
   - First check if a remembered custom path exists in `~/.gemini/config/screenshot-dir` (read it and verify the directory exists).
   - Otherwise, check the default location: `$HOME/Pictures/Screenshots`.
   - If neither exists, **ask the user** where their screenshots are saved. Once they provide a valid directory path, save it to `~/.gemini/config/screenshot-dir` so it is remembered going forward.

2. **Find the latest screenshot**:
   - List image files (`.png`, `.jpg`, `.jpeg`, `.webp`) in the resolved folder sorted by filesystem modification time (newest first):
     ```bash
     ls -1t "$SCREENSHOT_DIR" | grep -iE '\.(png|jpe?g|webp)$' | head -n 1
     ```
   - If no image files are found, tell the user the folder is empty and ask if they meant a different directory.

3. **Inspect the screenshot**:
   - Read the resolved image file using `read_file` with its absolute path, then address the user's request based on what is shown in the image.
   - If there are red-marked, circled, boxed, or otherwise annotated areas in the image, focus specifically on those areas.
