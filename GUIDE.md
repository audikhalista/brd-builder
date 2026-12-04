# How to build your BRD with Claude (Build Lab guide)

This guide walks you from an empty folder to a finished BRD in Google Docs. It takes about 10 minutes to set up and 20 to 40 minutes to answer the interview. No coding needed: you'll copy and paste one sentence, then click answers.

**What you'll end up with:** a BRD (Business Requirements Document) for your Build Lab project, as a Google Doc you can share, plus a copy in your own project folder.

## Before you start

You need:
- **VS Code** installed (https://code.visualstudio.com).
- The **Claude Code** extension in VS Code, signed in with your Claude account. In VS Code, open Extensions (the four-squares icon on the left), search "Claude Code", click Install, then sign in when it asks.
- 30 to 45 minutes and one real task that eats your time.

## Step 1. Create your project folder

1. Make a new, empty folder for your project. Keep it out of OneDrive, iCloud or Google Drive sync folders, and not directly on your Desktop.
   - Windows: `C:\work\brd`
   - Mac: a folder named `work` in your home folder, with `brd` inside it (`~/work/brd`)
2. In VS Code, click **File > Open Folder…** and choose that folder.
3. If VS Code asks "Do you trust the authors of the files in this folder?", click **Yes**.

Everything the BRD skill makes will be saved in this folder.

## Step 2. Open Claude Code in that folder

Click the Claude icon (the orange spark) at the top right of VS Code, or open the Command Palette (Ctrl+Shift+P on Windows, Cmd+Shift+P on Mac) and run **Claude Code: Open**. A Claude chat panel opens. It works inside the folder you just opened.

## Step 3. Connect Google Drive (one time)

The skill saves your BRD straight into Google Docs, so Claude needs access to your Google Drive.

1. Go to **claude.ai > Settings > Connectors** (or, in the Claude desktop app, **Settings > Connectors**).
2. Find **Google Drive** and click **Connect**. Sign in with your work Google account and allow access.
3. Back in VS Code, type `/mcp` in the Claude panel and press Enter. Google Drive should show as connected. If it doesn't, close the Claude panel and open it again.

If you skip this, the skill still works, but it saves a file you'll need to upload to Google Drive yourself.

## Step 4. Install the BRD skill

Copy this sentence, paste it into the Claude panel and press Enter:

> Set me up from github.com/audikhalista/brd-builder, follow BOOTSTRAP.md

Claude will show your folder's path (check it's the folder from Step 1), install the skill into that folder, and create a `brds` folder. If it asks permission to run a command, click **Yes** or **Allow**.

When it says it's done, **close the Claude panel and open a new one** so the skill loads.

## Step 5. Start your BRD

In the new Claude panel, type:

> start my BRD

1. **Pick your languages.** Two clickable questions come first: the interview language and the BRD language. Choose Bahasa Indonesia or English for each.
2. **Pick your theme.** For example Finance reconciliation, Audit findings drafting, Operations verification & QC, People mobility & hiring, or Data & growth insights. Pick Other if none fits.
3. **Answer the interview.** Claude asks 1 to 3 questions at a time, with answers you can click. Pick the closest answer, or choose Other and type your own.

## Step 6. Tips for the interview

- **Numbers beat adjectives.** "About 3 hours a week, 5 people" is better than "a lot of time".
- **Say whether you timed it or guessed.** Both are fine; the BRD just records which.
- **"I don't know" is a fine answer.** It becomes an open question in the BRD, not a made-up number.
- **Have a sample ready.** An anonymized example of the input (a ticket, a report, a form) makes the BRD much stronger. Never paste real customer data.
- **You can stop anytime.** Say "stop and write the BRD" and Claude writes it with gaps marked as open questions.
- Claude shows a checklist now and then: ✅ clear, ⚠️ vague, ❌ missing. That's how you know what's left.

## Step 7. Get your Google Doc

When the interview is done, Claude:
1. Writes the BRD in your chosen language.
2. Gives a **readiness verdict**: "Ready for Session 2" or "Needs work", with your top 3 weak spots.
3. Creates a **Google Doc** called `[BRD] Your project name` and gives you the link.
4. Saves a copy in your folder: `brds/your-project-brd.md`.

Open the link and check it reads right. Fix anything directly in Google Docs, or ask Claude to change it.

## Step 8. Share it and book your 1:1

1. In the Google Doc, click **Share** and add Ody and Mas Bintang as commenters.
2. Message Ody or Mas Bintang to book a 1:1 review before Session 2. Bring the one question the readiness verdict suggests.

## Updating the skill later

When we improve the skill, paste this into the Claude panel in your project folder:

> Update BRD Builder from github.com/audikhalista/brd-builder, follow BOOTSTRAP.md

Then close and reopen the Claude panel.

## Troubleshooting

| What you see | What to do |
|---|---|
| Typing `/plugin` opens a settings screen instead of running | That's normal in the desktop app and some VS Code versions. Use the sentence from Step 4 instead: Claude runs the install for you. |
| Questions come as plain text, not clickable buttons | Check you started a **new** Claude panel after installing. If Claude says "Clickable options aren't available here", answer with codes like `1b, 2a`. Still stuck? Ask Ody. |
| Claude says it can't find the BRD skill | Make sure VS Code has your project folder open (File > Open Folder), then open a new Claude panel. Or paste the setup sentence from Step 4 again. |
| Claude says Google Drive isn't connected | Redo Step 3, then open a new Claude panel and say "save my BRD to Google Docs". |
| You got a `.docx` that won't open | Ask: "save my BRD to Google Docs instead". |
| Claude stops: the folder is in OneDrive, iCloud or your home folder | Create a folder like `C:\work\brd` or `~/work/brd`, open it with File > Open Folder, and paste the setup sentence again. |
| "claude: command not found" during setup | Claude falls back to copying the skill. If that fails too, ask Ody. |
