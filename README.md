# Knowledge Engine — the assistant that finally remembers you

Local, offline memory for every AI assistant. One brain, every harness: DeepSeek Harness,
Claude Code, MiniMax Code, Strata, OpenCode and any agent that can read and write files.
Your memory lives as plain text on your own disk — no cloud, no account, no API key,
no subscription, no phone-home.

## What it feels like

- You said it once. It is true in every chat, forever, in every app you connect.
- It writes down what it learns by itself — you never ask it to remember.
- Dead ends are remembered, so nobody pays for them twice.
- When two facts disagree it stops and asks you which one is true, then holds that one.
- Lose the index and it rebuilds itself from your text. Lose nothing else, ever.

## How it works

A folder of plain-text fact cards, each with a two-tier trigger gate; a SQLite FTS5 index
over them; and a recall hook that injects only the cards whose gate the question actually
satisfies — before the model starts thinking. A local Memory Manager page lists everything
stored about you and is the only place anything can be deleted. Procedures (how a feature
was built, the files, the verify command) survive app updates and warn you when an app
moved on since the recipe was written.

## Getting it

The engine, the installer and the update channel ship exclusively with the
**Supported Bundle — $19 one-time**: [buy it here](https://payhip.com/b/ciUP0).
The bundle includes lifetime updates through a private repository (one command to update;
your memory folder is never touched), email support, and a 30-day no-questions refund.
If it saved you hours, [a donation keeps the updates coming](https://www.paypal.com/ncp/payment/8PTPK59VH9AUE).

This repository is the public home of the documentation and announcements: the guide, the
release notes, the ad page and this README. The code itself is distributed only with the
bundle, by design — one purchase, your copy forever, running entirely offline.

## What ships in the bundle

| Part | What it is |
|---|---|
| `KnowledgeEngine/engine` | The engine: SQLite FTS5 index, MCP server, recall hook, Strata plugin, Memory Manager page |
| `KnowledgeEngine/install_kit.py` | The installer — it finds Node itself and does everything else |
| `GUIDE HOW TO USE (READ ME).html` | The full guide, in plain language |
| `RELEASE-NOTES.md` | Every version, what broke and what fixed it |
| `knowledge/cards/getting-started` | Three example cards showing the shape of a fact |

**The kit arrives empty, on purpose.** Nothing of the maker's collection ships with it —
no facts, no machine notes, no personal library. Your memory is yours from minute one:
you and your assistant fill it together.

## Install — one message to your assistant

Paste this to any assistant that works on your files, then walk away:

```
Install the Knowledge Engine for me from the kit in this folder:

    PASTE_KIT_FOLDER_HERE

Open the INSTALL-INSTRUCTIONS.md inside the KnowledgeEngine folder in that
folder, and follow it. Do it all yourself - don't make me run commands.
```

About two minutes. It asks you one question — where the memory should live — and
finishes the job. The rules are written into the assistant's own instructions by the
assistant, so you never open a config file.

## What your machine needs

- Node.js 22 or newer (the installer finds it or tells you exactly how to get it)
- Windows, macOS or Linux — the folder travels
- Any assistant that can work on your files. That is the only real requirement.
- No GPU, no cloud, no account, no key.

## Honest limits

- Recipes are tied to your own machine — they travel with your folder, but nobody else's ship with the kit.
- No cloud means no automatic sync: two machines, two memories.
- It matches on words, not meaning — that is why facts are written as full sentences.
- The fast index is disposable; your facts are not. Back up that one folder.

## License

The software is governed by `EULA.md` (personal license, one purchaser per license, no
resale or redistribution). This repository's documentation is free to share and adapt.