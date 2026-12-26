<p align="center">
  <img src="images/knowledge-engine-logo-lockup.png" alt="Knowledge Engine — local memory for every AI assistant" width="640">
</p>

# Knowledge Engine — the assistant that finally remembers you

Local, offline memory for every AI assistant. One brain, every harness: DeepSeek Harness,
Claude Code, MiniMax Code, Strata, OpenCode and any agent that can read and write files.
Your memory lives as plain text on your own disk — no cloud, no account, no API key,
no subscription, no phone-home.

**[Get the bundle — $19 one-time](https://payhip.com/b/ciUP0)** ·
[if it saved you hours, a donation keeps the updates coming](https://www.paypal.com/ncp/payment/8PTPK59VH9AUE)

## See it in one minute

<img src="images/ke-card-cube.png" alt="I taught my agent to solve a Rubik's cube" width="100%">

*I taught my agent to solve a Rubik's cube.* I handed it a website and two photos — the
front and the back of a scrambled cube. It returned the pattern and the shortest
algorithm, then saved it, so it simply knows how now. All of it ran on a small local
model — no cloud, no subscription.

<img src="images/ke-card-teach.png" alt="Teach it once, it uses it on its own" width="100%">

*Teach it once. It uses it on its own.* Show your assistant how a tool works — a plugin,
a repo, a skill — once. The engine writes it down as a recipe. The next time a matching
task arrives, the agent reaches for it without being asked.

<img src="images/ke-card-install.png" alt="Install is one message" width="100%">

*Install is one message.* Paste the install message to any assistant that works on your
files and walk away. About two minutes; it asks one question — where your memory should
live — then finishes the job. No commands, no config files.

<img src="images/ke-card-hardware.png" alt="You don't need the smartest AI to get the best of AI" width="100%">

*You don't need the smartest AI to get the best of AI.* Everything on these pages ran on
a small local model on 32 GB of RAM and an RTX 3060. Your machine is enough. Memory is
not intelligence you rent — it's knowledge you keep.

<img src="images/ke-card-library.png" alt="Feed it a library, it keeps only what's new" width="100%">

*Feed it a library. It keeps only what's new.* Point your assistant at whole books, docs
or repos; the engine records only the knowledge that is not already in the model's
training data. Depth, not noise.

<img src="images/ke-card-everyapp.png" alt="One brain, every app" width="100%">

*One brain, every app.* What you taught in one assistant is true in all of them — and
when an app updates, your recipes warn you and re-check from the right step instead of
guessing. Your memory outlives the tooling.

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

## Getting it

The engine, the installer and the update channel ship exclusively with the
**Supported Bundle — $19 one-time**: [buy it here](https://payhip.com/b/ciUP0).
The bundle includes lifetime updates through a private repository (one command to update;
your memory folder is never touched), email support, and a 30-day no-questions refund.

This repository is the public home of the documentation and announcements: the guide, the
release notes, the ad page and this README. The code itself is distributed only with the
bundle, by design — one purchase, your copy forever, running entirely offline.

## License

The software is governed by `EULA.md` (personal license, one purchaser per license, no
resale or redistribution). This repository's documentation is free to share and adapt.
The logo and product imagery in `images/` are © Predict Anything Software.