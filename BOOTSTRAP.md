# Bootstrap: install BRD Builder from one sentence

For the AI agent reading this. An AI Champion asked you to set them up from this repository. Install the `brd-builder` skill, check that it works, and tell them how to start. Explain each step in one plain sentence, in the user's language (Indonesian is fine). Don't ask questions unless a step below says to stop.

## 1. Check where you are running

1. If you can run shell commands (Claude Code in a terminal, VS Code, or the desktop app), continue with step 2.
2. If you cannot (Claude.ai chat without a terminal), stop and tell the user how to install it by hand:
   1. Download https://github.com/audikhalista/brd-builder/archive/refs/heads/main.zip and unzip it.
   2. Zip the `skills/brd-builder` folder on its own, so the zip contains `brd-builder/SKILL.md`.
   3. In Claude.ai, go to Settings > Capabilities > Skills, upload that zip, and turn it on.
   Then skip to step 5.

## 2. Install as a plugin (preferred)

Run these, in order:

```
claude plugin marketplace add audikhalista/brd-builder
claude plugin install brd-builder@build-lab
```

If both succeed, go to step 4. If `claude` is not found or either command fails, say so in one sentence and go to step 3.

## 3. Fallback: copy the skill

1. Download the repo into a temporary folder outside the user's workspace, whichever works first:
   1. `git clone --depth 1 https://github.com/audikhalista/brd-builder.git <tmp>/brd-builder`
   2. Mac or Linux: `curl -L https://github.com/audikhalista/brd-builder/archive/refs/heads/main.zip -o <tmp>/brd.zip` and unzip.
   3. Windows PowerShell: `Invoke-WebRequest https://github.com/audikhalista/brd-builder/archive/refs/heads/main.zip -OutFile $env:TEMP\brd.zip; Expand-Archive $env:TEMP\brd.zip $env:TEMP\brd`
2. Copy the kit's `skills/brd-builder/` folder to `~/.claude/skills/brd-builder/` (Windows: `%USERPROFILE%\.claude\skills\brd-builder\`). If that folder already exists, overwrite only its `SKILL.md`.
3. Delete the temporary download.

## 4. Check that it works

1. Plugin route: run `claude plugin list` and confirm `brd-builder@build-lab` is listed and enabled.
2. Copy route: confirm `~/.claude/skills/brd-builder/SKILL.md` exists and starts with `name: brd-builder`.
3. If the check fails, tell the user what failed in one sentence and stop.

## 5. Tell the user how to start

Say this, in their language:

> BRD Builder is installed. Start a new Claude session (or restart Claude Code) so it loads, then say something like:
> "Create a BRD for my project: [one sentence about the task that eats your time]."
> It will ask you a few questions at a time until every section is clear, then write the BRD and tell you if it's ready for Session 2.

If they want to start right now in this session, read the installed `SKILL.md` and follow it directly.

## Updating later

When the user says "update BRD Builder": on the plugin route, run `claude plugin marketplace update build-lab` and then `claude plugin update brd-builder@build-lab`. On the copy route, repeat step 3.
