# Bootstrap: install BRD Builder from one sentence

For the AI agent reading this. An AI Champion opened their own project folder in VS Code, opened Claude Code there, and asked you to set them up from this repository. Install the `brd-builder` skill **into the current folder**, check that it works, and tell them how to start. Explain each step in one plain sentence, in the user's language (Indonesian is fine). Don't ask questions unless a step below says to stop.

## 1. Check where you are running

1. If you cannot run shell commands (Claude.ai chat without a terminal), stop and tell the user how to install it by hand:
   1. Download https://github.com/audikhalista/brd-builder/archive/refs/heads/main.zip and unzip it.
   2. Zip the `skills/brd-builder` folder on its own, so the zip contains `brd-builder/SKILL.md`.
   3. In Claude.ai, go to Settings > Capabilities > Skills, upload that zip, and turn it on.
   Then skip to step 6.
2. Work in the current folder (the one open in VS Code). Print its path in one sentence so the user can confirm it's their project folder.
3. If the current folder is the user's home folder, or the path contains `OneDrive`, `iCloud`, `Mobile Documents`, `Dropbox`, `Google Drive` or `CloudStorage`, stop. Ask them to create a project folder (for example `C:\work\brd` on Windows or `~/work/brd` on Mac), open it in VS Code with File > Open Folder, and paste the setup sentence again.

## 2. Install as a plugin for this folder (preferred)

Run these in the current folder, in order:

```
claude plugin marketplace add audikhalista/brd-builder --scope project
claude plugin install brd-builder@build-lab --scope project
```

This writes `.claude/settings.json` in the folder, so the skill is on whenever Claude Code opens this folder. If both succeed, go to step 4. If `claude` is not found or either command fails, say so in one sentence and go to step 3.

## 3. Fallback: copy the skill into this folder

1. Download the repo into a temporary folder outside the project folder, whichever works first:
   1. `git clone --depth 1 https://github.com/audikhalista/brd-builder.git <tmp>/brd-builder`
   2. Mac or Linux: `curl -L https://github.com/audikhalista/brd-builder/archive/refs/heads/main.zip -o <tmp>/brd.zip` and unzip.
   3. Windows PowerShell: `Invoke-WebRequest https://github.com/audikhalista/brd-builder/archive/refs/heads/main.zip -OutFile $env:TEMP\brd.zip; Expand-Archive $env:TEMP\brd.zip $env:TEMP\brd`
2. Copy the kit's `skills/brd-builder/` folder to `.claude/skills/brd-builder/` inside the current folder. If it already exists, overwrite only its `SKILL.md`.
3. Delete the temporary download.

## 4. Prepare the folder

Create a `brds/` folder in the current folder. Local copies of BRDs are saved there.

## 5. Check that it works

1. Plugin route: run `claude plugin list` in the current folder and confirm `brd-builder@build-lab` is listed with scope `project` and enabled.
2. Copy route: confirm `.claude/skills/brd-builder/SKILL.md` exists in the current folder and starts with `name: brd-builder`.
3. If the check fails, tell the user what failed in one sentence and stop.

## 6. Tell the user how to start

Say this, in their language:

> BRD Builder is installed in this folder. Close this Claude Code tab and open a new one (or reload VS Code) so it loads, then say: "start my BRD".
> It asks which languages you want, then a few clickable questions at a time, then writes the BRD as a Google Doc. Connect Google Drive first if you haven't (see the guide).

If they want to start right now in this session, read the installed `SKILL.md` and follow it directly.

## Updating later

When the user says "update BRD Builder": on the plugin route, run `claude plugin marketplace update build-lab` and then `claude plugin update brd-builder@build-lab --scope project` in this folder. On the copy route, repeat step 3.
