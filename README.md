# BRD Builder

A Claude skill that helps AI Champions in the Build Lab turn a pain point into a clear, measurable BRD (Business Requirements Document). It interviews ("grills") you one to three questions at a time until every must-have section is clear, then writes the BRD from a fixed template and gives a readiness verdict.

The lesson behind it: usage is not impact. A BRD is done when the project is measurable, not just when it works.

## What's here

| Path | What it is |
|---|---|
| `brd-builder/SKILL.md` | The skill itself |
| `examples/ai-notetaker-brd.md` | An example BRD produced by the skill (AI notetaker for internal syncs) |

## Install

**Claude.ai (web or desktop app)**
1. Zip the `brd-builder` folder (the zip must contain `brd-builder/SKILL.md`).
2. Go to Settings > Capabilities > Skills and upload the zip.
3. Turn the skill on.

**Claude Code**
Copy the folder into your skills directory:
```bash
mkdir -p ~/.claude/skills
cp -r brd-builder ~/.claude/skills/
```
Use `.claude/skills/` inside a project instead to share it with that project only.

## Use it

Start a chat and say something like:
- "Create a BRD for my project"
- "Draft my BRD: our CS team spends hours tagging tickets by hand"

If you give context up front, the skill skips the opener and goes straight to grilling. It shows a ✅ / ⚠️ / ❌ checklist as it goes, never invents numbers (it writes `TBD (open question)` instead), and ends with a "Ready for Session 2 / Needs work" verdict.

Ask for a `.docx` at the end if you want a Word version.
