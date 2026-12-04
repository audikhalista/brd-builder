# BRD Builder

A Claude skill that helps AI Champions in the Build Lab turn a pain point into a clear, measurable BRD (Business Requirements Document). It interviews ("grills") you one to three questions at a time until every must-have section is clear, then writes the BRD from a fixed template and gives a readiness verdict.

The lesson behind it: usage is not impact. A BRD is done when the project is measurable, not just when it works.

## New here? Read the guide

Step-by-step for champions, from an empty folder to a BRD in Google Docs: [GUIDE.md](GUIDE.md) (also as a [Google Doc](https://docs.google.com/document/d/1i6tpcAhOW7W8OJgA0PM8lfzOGf9n8Yi0d57R8m6mMpc/edit)).

## What's here

| Path | What it is |
|---|---|
| `skills/brd-builder/SKILL.md` | The skill itself |
| `.claude-plugin/plugin.json` | Plugin manifest for Claude Code |
| `.claude-plugin/marketplace.json` | Makes this repo its own plugin marketplace (`build-lab`) |
| `GUIDE.md` | Beginner step-by-step guide for champions |
| `BOOTSTRAP.md` | Steps Claude follows when you ask it to set you up from this repo |
| `examples/ai-notetaker-brd.md` | An example BRD produced by the skill (AI notetaker for internal syncs) |

## Install

**Quickest: let Claude do it.** Open your project folder in VS Code, open Claude Code there and paste this. It installs the skill into that folder:

> Set me up from github.com/audikhalista/brd-builder, follow BOOTSTRAP.md

Or install by hand:

**Claude Code (plugin, recommended)**

Run these two commands inside Claude Code:
```
/plugin marketplace add audikhalista/brd-builder
/plugin install brd-builder@build-lab
```
Then restart Claude Code if it asks. The skill triggers on its own when you ask for a BRD, or you can call it directly with `/brd-builder:brd-builder`.

To get updates later: `/plugin marketplace update build-lab`.

**Claude.ai (web or desktop app)**
1. Download the `skills/brd-builder` folder and zip it (the zip must contain `brd-builder/SKILL.md`).
2. Go to Settings > Capabilities > Skills and upload the zip.
3. Turn the skill on.

**Claude Code without the plugin**
Copy the skill folder into your skills directory:
```bash
mkdir -p ~/.claude/skills
cp -r skills/brd-builder ~/.claude/skills/
```

## Google Docs (recommended)

The skill saves the finished BRD as a Google Doc. For that, connect Google Drive once:
- **Claude desktop app:** Settings > Connectors > Google Drive > Connect.
- **Claude Code:** add the Google Drive connector in your Claude settings (it carries over), or check with `/mcp` that it's connected.

Without it, the skill saves a Markdown file you can upload to Drive and open with Google Docs.

## Use it

Start a chat and say something like:
- "Create a BRD for my project"
- "Draft my BRD: our CS team spends hours tagging tickets by hand"

If you give context up front, the skill skips the opener and goes straight to grilling. It shows a ✅ / ⚠️ / ❌ checklist as it goes, never invents numbers (it writes `TBD (open question)` instead), and ends with a "Ready for Session 2 / Needs work" verdict.

At the end it saves the BRD as a Google Doc and gives you the link.
