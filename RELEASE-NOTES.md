# Knowledge Engine - Release Notes

## Version 1.9 (kit build 2026-12-25) - it remembers the decision, not just the words

**What was wrong:** the recall was 100% lexical, and four filters each dropped the card that
mattered. A DSH session asked the agent to "make sure the ai that makes a music works"; the
decision "that app folder was DELETED and must never be recreated" was stored, and it did not
arrive. Measured: 18 content terms produced **8 candidates, 0 of them about the app**. The
cause was four separate mechanisms - the gate was a literal string match, the card had to share a
title word with the prompt, BM25 was dominated by high-frequency words ("video" 289 cards,
"plugin" 131, "check" 135) while "music" (44) never reached the floor, and the coverage bar
counted every content term while `termDocumentFrequencies()` stopped after 12 tokens, so the
tail of every prompt was treated as *specific* and could never be covered. A registration gap
made it worse: the second harness saw 15 of the 21 skills, so it never even offered the skill
whose description carries the deletion note.

**What was added:**

- **A local, CPU-only embedding runtime.** `bge-small-en-v1.5`, int8 ONNX, one thread, no CUDA
  provider - measured **103.2 MB** resident (the ceiling is 200 MB), so the GPU stays with the
  renderers. It builds a vector index of 1331 cards, 6702 gate phrases and 73 skill descriptions
  in about nine minutes. When it is down, the recall degrades to word matching and the turn
  continues normally: a card is never invisible because a vector failed.
- **Recall is now words AND meaning.** The lexical ranking (BM25 over the prompt's *specific*
  terms only) and the semantic ranking are fused with reciprocal rank fusion. The `required` tier
  of the gate stays **literal** - a semantic match never overrides a missing required phrase - and
  the `any` tier is satisfied by a literal match *or* by meaning.
- **Facts need a wording bridge; decisions travel by meaning.** A fact is admitted when the
  prompt and the card share a rare word in the card's title or tags. A decision or constraint is
  admitted on subject similarity alone, because a constraint is about a subject, not about a
  question. That split is measured, not guessed: with bge-small the two relevant cards scored
  0.657 / 0.666 while the noise cards scored 0.612-0.690 - the ranges overlap, so no absolute
  cosine threshold can separate them.
- **The guardrail lane.** Cards tagged `decision`, `constraint`, `preference`, `correction`,
  `rule` or `lesson` are injected **before** the facts, uncapped, so the constraint is read
  before the background. A decision stated once now reaches the prompt that describes the
  situation instead of naming the rule.
- **The correction lane.** "I told you", "as I said", "last time I", "we agreed" - the thresholds
  relax for that turn and the decision is repeated back to the user, **even if it was already
  injected earlier in the same conversation**.
- **Standing rules travel as one line each.** Every standing rule now carries a `short` form,
  and the block went from about **6,500 characters to 589**. The block is also uncapped now, so
  the fourth rule is not silently dropped.
- **The skill pointer arrives by meaning.** "The ai that makes a music" now surfaces the
  `ace-music-v1-flash` skill in the first turn, in both harnesses - and the second harness links
  all 21 of the Knowledge Engine's skills instead of 15.
- **The failing conversation became the regression test.** The exact prompt, its negatives, the
  forbidden titles and the guardrail and correction cases are permanent entries in the recall
  corpus. Two of the planned negatives turned out to be wrong on measurement ("install the
  ffmpeg skill" and "render my logo as a gif" do have a subject in the corpus), and the entries
  now assert the real behaviour with the reason recorded.
- **The turn got cheaper, measured.** A recall now costs **141 ms** of engine work; the rest of
  a turn is Windows starting the process (323 ms for a bare `node -e 0`). Four things were
  measured and fixed: the vector index is read as a float32 sidecar instead of being decoded
  from float16 on every turn (474 ms to 90 ms), the loopback client no longer pays for
  `fetch()`'s first-call connection pool, the shard runs its migrations once instead of on every
  open, and the negative lane reads exactly the dead ends instead of running a second
  full-text search over the whole corpus. The integrity check is remembered for ten minutes
  instead of walking every page of a 30 MB shard on every process open.

**For the user:** nothing to do. A decision you stated once is applied every time the situation
recurs, in every harness, whether or not you repeat the subject.

---

## Version 1.8 (kit build 2026-12-22) - nothing is capped, the gate is the filter, one delivery per conversation

**What was wrong:** the engine decided how much the assistant got. `kb_search` returned five cards
by default and the per-turn recall injected four, and the injected card bodies were cut at 700
characters - so a project JSON stored in a card arrived with its tail missing, and the assistant
reported the truncation instead of reading the whole card. The assistant could not see why a card
answered, could not fix a card that answered the wrong question without editing the card file by
hand, and got the same cards again on every search in the same conversation.

**What was added:**

- **Nothing is capped.** `kb_search` returns every card that passes the trigger gate and the
  relevance floor - `limit: 0` means "no slice", and the default is now unlimited. The per-turn
  recall injects every relevant card, and card bodies are delivered whole (the 700-character cut is
  gone; the longest body in this corpus is 4060 characters). The only ceilings left are policy:
  the capability lane (three skills, two tools) and the standing-rules block (three cards).
- **The gate is the filter, and the assistant owns it.** `kb_correct` now takes the whole gate in
  one call - `required`, `any`, `tags`, `tagsMerge` - so a card that answers the wrong question is
  fixed in one step instead of by editing the card file. Every card in a search result prints its own
  gate line, and a gate that makes the card unreachable is reported as a warning at the moment it is
  written. `kb_scope_audit` reports the umbrellas: the `any` phrases carried by six or more cards,
  with the cards under each.
- **One delivery per conversation.** The tool path and the automatic recall now share one
  fingerprint ledger. A card already delivered is not delivered again; the search says so honestly
  ("All N matching cards were already delivered earlier in this conversation. Nothing new.") and
  never claims there is no matching knowledge. A card whose content changed comes back marked
  `(updated)`. `session` puts the tool on the same ledger as the recall, `repeat: true` bypasses the
  suppression on purpose.
- **The corpus was re-curated.** Because uncapped output is only safe when the gates are tight, the
  umbrella `any` phrases - the ones carried by six or more cards, which filter nothing - were
  removed from the tier and replaced by phrases drawn from each card's own title and tags. 638 cards
  were re-gated and reindexed; the flood measurements fell from 88 to 4 cards for "strata", 42 to 6
  for "knowledge engine", 23 to 2 for "remotion", 19 to 1 for "ace music". No card was pushed out of
  reach by the pass, measured with the engine's own tokenizer and its own reach rule.
- **Procedures are gated by their own name.** A procedure's gate is derived at index time: the app
  name it already says in its title, and the leading words of the feature it documents. The app slug
  no longer opens every procedure of that app.

**For the user:** the assistant gets all the knowledge that answers the question, whole, once. When
something irrelevant shows up, the assistant fixes the gate instead of leaving it in your context.

## Version 1.7 (kit build 2026-12-16) - the two-tier gate: nothing unrelated gets through

**What was wrong:** `kb_search` had no gate at all. It returned every card that shared one common
token with the keyword, so a search for "ACE-Step music GGUF llama.cpp webui" came back with a card
about an unrelated model and a card about an unrelated image model - ten cards, none of them about
ACE-Step. The card metadata that could have prevented this was in the search result all along; it
was simply never used as a filter. The injection path was already gated, which is why a turn could
feel right while a search on the same subject felt wrong.

**What was added:**

- **The search path applies the gate.** A card that carries trigger phrases may only answer a
  keyword that satisfies them. The filter runs inside the SQL, so the result limit is applied to
  eligible rows only - a pile of ineligible near-misses can no longer push the right card out of
  the candidate set.
- **Two tiers, one vocabulary.** `required` is the AND tier: every phrase must be present.
  `any` is the OR tier: one phrase is enough. The two combine with AND, so a card can demand
  "ACE" *and* "Cookies" and still answer a question that says "VideoScript" or "VSP". The old
  field `requires` was renamed to `any`, because it held OR semantics while its name read like the
  AND tier - that mismatch is what made the confusion possible. Old cards keep working: `requires`
  is still read as `any`.
- **"No matching knowledge cards." is a correct answer.** When nothing passes the gate the engine
  says so and stops. It does not widen the query to fish for near-misses.
- **The gate is decided when the card is written.** `kb_learn` and `kb_correct` take `required`
  and `any`. The instructions say what the tiers are for: `required` names the words the question
  must contain, `any` names the ways the user might refer to that same subject. A careless `any`
  phrase is exactly what puts unrelated knowledge in front of the user later.
- **The audit now measures the real thing.** `kb_scope_audit` reports the cards with no gate, the
  gates that are unreachable (a phrase nobody would type), the weak gates (a single word carried by
  a quarter of the corpus) and the phrases that sit in both tiers. The engine also has a
  `gate-coverage` command that answers the question directly: for this keyword, how many cards
  does the gate actually let through.
- **Procedures are gated too.** A procedure used to carry no trigger phrases at all, so it
  answered every keyword that shared a word with it. A procedure now answers when the keyword
  names its app or its feature.
- **The whole corpus was re-curated to match.** All 1029 cards carry a gate now, but the first
  curation pass put each card's most specific terms in the AND tier. That reads well and answers a
  question nobody asks: a reader types the SUBJECT, not the card's own title. Measured on the
  result: 350 of the cards could not answer a question built from their own title, and the dead
  end about the failing OpenSSL extraction - the one the recall corpus test expects to reach - was
  among them, so the search for that question came back with unrelated cards instead of the right
  one. Those cards now fold the AND tier into the OR tier: the curated trigger phrases still
  decide, and the card can answer its own subject. The standing rules carry no gate at all, because
  they bypass the keyword gates by contract.

**For the user:** a search now returns the cards that answer the question, or nothing. An
unrelated card in the context is no longer something the engine can do by accident.

## Version 1.6 (kit build 2026-12-16) - smart injection: triggers fire on any phrasing, standing rules travel every turn

**What was wrong:** injection was all-or-nothing. A card carried at most three scope phrases and
they all had to match; personal facts were dumped into every MCP connection and every turn whether
they answered the question or not; and a vague prompt like "continue" had no way to find its subject,
so it either dragged in everything or nothing. The universal rules the user set for the agent itself
had no guaranteed delivery path at all.

**What was added:**

- **Trigger phrases fire on ANY phrasing (OR semantics).** A card can carry up to eight trigger
  phrases and is injected as soon as the prompt contains any one of them. A card about one project
  can name every way the user might call it, and it never lands in an unrelated turn.
- **Standing rules: the `always` flag.** `kb_learn` or `kb_correct` with `always: true` injects the
  card on EVERY turn, whatever the prompt is about. The standing-rules block is capped at three
  cards and is reserved for the universal rules the user set for the agent itself; project knowledge
  keeps getting trigger phrases instead.
- **The profile leak is gone.** Personal facts are no longer dumped into every MCP connection or
  into every turn. They travel like any other card - a trigger phrase when the fact belongs to one
  subject, the `always` flag when it is a standing rule, or a plain search when you need it.
  `kb_profile` still reads them on demand.
- **Vague prompts borrow their subject.** When the harness supplies the recent human messages, a
  subjectless prompt ("continue") searches with the last substantive one instead of injecting
  nothing or everything.
- **`kb_learn` suggests scopes.** An unscoped card comes back with `scopeSuggestions` - the tags the
  reach rule would accept as a scope - so the agent brainstorms every way the user might phrase the
  subject and sets the best ones with `kb_correct`.
- **The Memory Manager shows the injection story.** Every card displays its trigger phrases, a
  standing-rule badge, and how many conversations it was injected into and when - read-only, like
  everything on the page.

**For the user:** your universal rules now arrive on every turn by name; everything else stays out
of the conversation until its subject comes up. The Memory Manager shows what travels and when.

## Version 1.5 (kit build 2026-12-15) - the Memory Manager: your memory is yours to prune

**What was missing:** you could teach the engine anything about yourself, but you could not see
everything it held about you in one place, and nothing could be deleted at all - not by you, and
(deliberately) not by the AI either.

**What was added:**

- **A Memory Manager page.** Double-click `.kb\memory-manager.bat` (or run `node .kb\engine.mjs ui`)
  and a local page opens on 127.0.0.1 listing every card in the personal topics, with search, topic
  filter, full text and pictures. It works with any harness - it is a plain browser page.
- **Deletion is the user's alone.** The page is delete-only by construction: it has no add or edit
  surface, there is no delete MCP tool and no CLI delete command. When you ask an AI to delete
  something, it points you to the page. Deletion is permanent - card file, index rows and the
  picture when no other card uses it - after a confirm dialog.
- **Personal topics are configurable.** `.kb\personal-topics.json` (a JSON array) widens the engine's
  default profile topics; without the file, the default applies and a fresh install needs no setup.

**For the user:** open `.kb\memory-manager.bat` any time to see what your AI knows about you and
prune what it should not keep.

## Version 1.4 (kit build 2026-12-14) - the engine injects only the knowledge that answers the question

**What was wrong:** the engine answered every prompt with a pile of knowledge, not with the knowledge that fits. The
recall gate required a card to contain most of the question's words, and on a short or vague prompt that gate stopped
meaning anything: the prompt "continue" produced 14 recall candidates and passed 11 of them, because the gate only
checked that a prompt word appeared somewhere in the card text. The procedure channel had no limit at all, so a
prompt naming one app could pull in every procedure that shared a single common word with it - 9 to 11 pointers where
2 were relevant. The cost was paid in context: the assistant read knowledge it did not need before it could answer.

**The fix:**

- **Every card can carry a scope.** A card now has a `requires` field: the subject it may only answer questions about.
  `kb_learn` takes it, the card file stores it, the validator checks it, and the recall gate enforces it. Say "remember
  this for the video editor only" and the card comes back when the conversation is about the video editor, and stays out
  of the way when it is not.
- **A prompt that names no subject injects nothing.** A question of one common word ("continue", "help") no longer
  drags in unrelated cards; only the user profile block is injected. The decision is measured, not guessed: a word is
  a subject when it is rare enough in the corpus (at most 6 percent of the cards), and the injection budget shrinks as
  the prompt gets vaguer.
- **The procedure channel is capped and ranked.** At most two procedure pointers a turn, and only for the app the prompt
  actually names.
- **The matching is word-based.** Terms are compared as whole words with light plural normalisation, so "map" no
  longer matches inside "company".

**For the user:** nothing to do. (Historical: the sellable kit no longer ships any library -
superseded 2026-12-23 by the owner rule that the kit arrives empty and buyers build their own
memory.) The engine is scoped, so a fresh install answers short prompts with silence instead of noise.

---

## Version 1.3 (kit build 2026-12-13) - dead ends are now recalled, not re-researched

**What was wrong:** a negative result - "this is impossible on this machine", an exhausted approach, a dead end - was
stored as an ordinary fact card, but recall never brought it back. The coverage gate requires a card to contain most of
the question's words, and a dead end is written in the vocabulary of the failure ("slow scans", "access denied", "Burn
bundle") while the question that meets it again is phrased in the vocabulary of the goal ("recover deleted files",
"extraction failing"). The gate therefore dropped exactly the cards that mattered most - measured on 2026-12-13, the
dead end that was the search's own top hit was filtered out of the recall. Days later the same question came back, the
assistant got no injected knowledge, and it spent hours re-researching what was already proven impossible, ending on
the same "cannot be done" answer.

**The fix:**

- **A dedicated negative-knowledge lane.** `engine\lib\recall.mjs` now recognises dead-end and limitation cards (tagged
  `dead-end` / `limitation`, or written with "impossible", "not possible", "doesn't work", ...) and gives them their own
  channel: a negative card that is a strong search hit is injected even when its words do not cover the question. The
  lane is capped at two cards a turn, and a card still has to share at least one specific term, so it can never flood
  the context.
- **A looser retrieval floor for the lane.** `engine.mjs` search accepts a `floorRatio`, and recall reads a second,
  looser pass so a dead end ranked below the default floor still reaches the lane. The positive-fact path is unchanged,
  so normal recall behaves exactly as before.
- **Negative results are first-class knowledge.** The contract (`AGENTS.md`) and the `kb_learn` tool now state that a
  conclusion of "impossible" is a fact to store before answering - the goal, the reason, and the proof - tagged
  `dead-end`, named in both the goal vocabulary and the failure vocabulary.

**For the user:** nothing to do. Install or update the kit and the assistant stops re-researching what it already proved.
Both harnesses (the prompt hook and Strata) share the one recall core, so both benefit.

---

## Version 1.2 (kit build 2026-12-10) - the engine now reaches harnesses without a prompt hook

**What was wrong:** the automatic recall only worked in harnesses that support a `UserPromptSubmit` hook
(MiniMax Code, OpenCode, Claude Code). The Strata harness has no such hook, so in Strata the assistant started
every turn with an empty head and only found a fact if it happened to think of searching the memory first.
A lesson Roy had already taught it - "never answer comparisons from the first search-result list" - was therefore
missed twice in a row, even though it was stored and the index was healthy.

Two further gaps made it worse:

- **The recall gate counted the question's own words.** "whats the best local image editing ai now?" wrapped four
  content words in four framing words, so a card that covered the question looked like a partial match and was
  dropped. A correct lesson the gate rejected was worse than no lesson: it failed silently.
- **The engine's skills were invisible in Strata.** The harness only scans its own skill folder, so the
  `deep-research` skill Roy had installed was never offered to the agent that needed it.

**The fix:**

- **One recall core, every harness.** `engine\lib\recall.mjs` now decides *what* to recall; `engine\hooks\recall.mjs`
  (the MiniMax Code hook) and `engine\strata\kb-recall-plugin.mjs` (the new Strata plugin) are thin wrappers around it.
  The two harnesses can no longer disagree about what the assistant is told.
- **The gate measures the question, not the wrapper.** Framing words ("what", "which", "now", "actually") and
  pleasantries are no longer counted as content, so a conversational question matches the card that answers it.
- **Strata gets per-turn injection.** `engine\strata\kb-recall-plugin.mjs` is a Harness plugin that asks the engine
  what is relevant to the message on the first step of every turn and hands the answer to the agent, exactly the way
  the hook does. It runs the hook as a child process on purpose: the engine opens a SQLite database, and that should
  never happen inside the long-lived agent process. A broken engine can never break a turn - the plugin falls back to
  no injected context.
- **The engine's skills are visible in Strata.** The installer now links the skill folders into the folder the Strata
  harness scans, so `deep-research` is offered to the agent that needs it.
- **The corrected answer is stored as its own fact.** "The best local image model is MiniMax-H3-Image" is now a
  fact card of its own, so it is recalled directly instead of only being implied by a lesson card.

**Kit content in this build:** the shared card library now ships 807 cards across 31 topics, including the new
`videoscriptproject` topic. The personal `user` and `policy` topics stay out, and every shipped card is scrubbed
of names and machine paths, so the kit carries the knowledge and none of the person.

**For the user:** nothing to do. Install or update the kit and both harnesses recall the same knowledge the same way.
The engine still reports version `1.0.0`.

---

## Fix (kit build 2026-12-10) - the MCP server starts again

**What was wrong:** `engine\mcp-server.mjs` used `await` inside the plain (non-async) stdin line handler,
so the file failed to parse with `SyntaxError: Unexpected reserved word` and the MCP server never started.
Every `kb_*` tool was unavailable to the assistant, even though the engine itself was fine.

**The fix:** the stdin line handler is now `async`, which is what the `await` inside it always needed.

**For the user:** nothing to do - install or update the kit and the server starts. Nothing about the
advertised behavior changes; this repair makes the shipped behavior match what the pages already claim.

---

## Version 1.1 (kit build 2026-12-09) - the assistant writes the contract, the user never pastes

**What changed:** the install and update instructions now *command the assistant* to write the contract
(`AGENTS.md`) into its own permanent instructions file, and the two short messages say so in as many words.
Before this, that step was only implied, so it was easy for the assistant to leave it to the user.

- `INSTALL-INSTRUCTIONS.md` step 6 and `UPDATE-INSTRUCTIONS.md` step 5 now say, in plain words: **do it
  yourself, the user must never paste, type or open a prompt file for this.** The assistant may use a script,
  an edit tool or a text editor - whatever is cleanest - because the result is what matters, not the method.
- The contract is written between two markers (`<!-- knowledge-engine:begin -->` ... `<!-- knowledge-engine:end -->`),
  so a later update **replaces it in place**, and any other content in the instructions file is kept. An older
  pasted copy outside the markers is removed, so the rules are never there twice.
- `AI-INSTALL-PROMPT.txt` and `AI-UPDATE-PROMPT.txt` now end with: "don't make me paste the contract - write it
  into your own instructions file yourself, exactly as the instructions say."
- `AGENTS.md` (the contract) and `SKILL.md` tell the assistant the same thing, so the rule holds no matter which
  file the assistant reads first.
- The installer is unchanged by this: it still copies the engine, the cards, the skill and the contract into the
  memory folder, and it still never touches the assistant's own configuration files. The engine still reports
  version `1.0.0`.

**For the user:** nothing changes to do. The install and update messages are still a few lines, and the contract
is still written for you - by the assistant, not by you.

---

## Version 1 (1.0.0) - first release

**Released:** 2026-12-09
**Product:** Knowledge Engine - a local, offline memory for AI assistants
**Kit:** `KnowledgeEngine\` (engine + contract + installer), plus `GUIDE HOW TO USE (READ ME).html` and `KNOWLEDGE-ENGINE-AD.html`
**Engine version reported by the MCP server:** `1.0.0`
**License model:** the kit ships code and documentation. A starter library of general reference fact cards was once bundled; it was removed from the sellable kit on 2026-12-23 (owner rule: buyers build their own memory) - the kit now arrives empty apart from three example cards. No personal facts of the maker ship: the `user` and `policy` topics were never included.

---

### The one-paragraph version

Your AI assistant forgets everything the moment you close the chat. Version 1 of the Knowledge Engine gives it a
memory that lives on your own disk, and with it the habits you always wanted from a good colleague: it recalls
before it answers, it writes down what it learns, it corrects itself when it was wrong, it asks you when two facts
disagree, and it keeps the recipes for how you fixed things in the past. No cloud, no account, no API key, no
subscription, no telemetry. The knowledge is yours in plain text; the fast index is disposable.

---

## 1. What is in the box

| Path | What it is |
| --- | --- |
| `KnowledgeEngine\engine\` | The engine source: the search engine, the MCP server, the automatic recall, the picture and procedure libraries, the shared-environment helper, the card and procedure formats, the card validator, the cleanup tool, and the test suite. Pure Node, zero npm dependencies. |
| `KnowledgeEngine\AGENTS.md` | The contract. The single hand-written source of the instructions the assistant works by. |
| `KnowledgeEngine\SKILL.md` | A pointer to `AGENTS.md`, installed as a skill. It cannot drift from the contract. |
| `KnowledgeEngine\INSTALL-INSTRUCTIONS.md` | The exact install steps your assistant reads and follows by itself. |
| `KnowledgeEngine\UPDATE-INSTRUCTIONS.md` | The exact upgrade steps for a newer kit. |
| `KnowledgeEngine\AI-INSTALL-PROMPT.txt` / `AI-UPDATE-PROMPT.txt` | The short, paste-able messages that trigger install and update. |
| `KnowledgeEngine\install_kit.py` | The installer and updater. Installs, upgrades, rebuilds the index, writes `PATHS.txt` / `PATHS.json`. It never touches the assistant's own configuration files. |
| `GUIDE HOW TO USE (READ ME).html` | The tutorial: what you get, install, update, verification tests, and how to teach it facts, skills, procedures and images. |
| `KNOWLEDGE-ENGINE-AD.html` | The product page: the benefits, the everyday difference, the system requirements, and the honest limits. |
| `RELEASE-NOTES.md` | This file. |

---

## 2. What you get

### 2.1 A memory that persists

- **Every fact is one clear sentence.** Not a paragraph you have to re-read, not a keyword list - one self-contained
  statement, so the answer can be used as-is.
- **Plain text, fully yours.** Open any fact in Notepad, edit it by hand, and it is still live. Your knowledge is
  readable by you, not locked inside a product.
- **Grouped the way you think.** Facts are grouped by topic and carry retrieval tags, so the assistant can narrow
  down to exactly the area your question is about.
- **Two shelves in one place.** Your own knowledge sits alongside the framework documentation you keep locally.
  What is *yours* always ranks first.
- **It covers the whole machine, not just chat.** The same engine also reaches the offline tool documentation and
  the shared knowledge topics that ship with the database.
- **Facts about you are always in the room.** Your name, your preferences and your machine are recalled whenever
  they matter, not only when the question happens to match.

### 2.2 Answers that arrive instantly, at any size

- **Local and immediate.** The lookup happens on your own disk, so there is no waiting for a server and no lag.
- **Code-shaped questions work too.** Identifiers, error codes, file names and paths (`0xC0000135`,
  `install_kit.py`) match exactly instead of being broken into meaningless words.
- **It only looks where it needs to.** The engine decides which parts of your knowledge a question can possibly be
  about before it searches, so the answer is not buried in unrelated material.
- **Short, focused answers.** You get the handful of facts that actually answer the question - not a dump.
- **It gets better, not heavier.** Wrong facts are corrected in place, dead ends are remembered once and never paid
  for twice. The database grows in value, not in weight.
- **Works even without MCP.** The same engine is available as a plain command line, so any assistant with Node can
  use the same memory.

### 2.3 It writes, corrects and asks

- **It saves on its own.** When it learns something new from you, it stores it as a fact you can read later.
- **It fixes itself.** When it discovers a stored fact is wrong, it replaces that fact instead of keeping an
  outdated version around to confuse a later answer.
- **It asks when facts disagree.** A fact stated twice with two different values is a contradiction, not a
  correction: the new claim is parked, you are asked which value is true, and the truth is settled only when you
  say so. Unsettled disagreements stay visible until they are closed.
- **Two agents cannot corrupt each other.** Concurrent writes are serialized, so parallel work stays clean.

### 2.4 Automatic recall - it arrives before the answer

- **The knowledge is there before it starts thinking**, so the answer comes out in the assistant's own voice with
  no "let me look that up" and no "according to the knowledge base".
- **Only what matters comes along.** A card is pulled in when it genuinely covers the question. "Hello" pulls in
  nothing.
- **Kept short and tidy.** Up to four topic facts plus a few facts about you, with each one length-capped, so a long
  note can never flood the conversation.
- **Nothing repeats itself.** A fact that has not changed is not read out again every turn.
- **Your toolkit is described on demand.** When - and only when - you ask about skills, tools or capabilities, a
  fresh inventory of the engine tools, the local skill library and the local binaries is placed in front of the
  assistant, so it can answer from the machine itself.

### 2.5 Recipes - "how I did it", not just "what is true"

Facts are the easy half. The hard half is the recipe, and that is what stops you from paying for the same work twice.

- **It remembers the recipe, in order.** The steps, the files each step touches, the app version it was verified
  against, the one command that proves it works, and the traps that cost you an afternoon.
- **You never restate steps you already gave.** Ask for a feature by name and it picks up where it left off.
- **It tells you when the app moved on.** The version is compared and the files it touches are re-checked, so it
  can say "the app updated, re-verifying from step 3" instead of guessing, or silently rebuilding something that no
  longer fits.

### 2.6 Skills

- **A recipe it can follow without you.** Say "save that as a skill so you can do it next time without asking", and
  it becomes an editable instruction file it can pick up on its own.
- **One copy, edited in place.** Never a second version to fall out of sync.
- **A full inventory of what it can do.** The engine walks your local skill tree and can answer "list everything
  you have" - grouped by collection, with the local tools and binaries included.

### 2.7 Picture memory

- **Ask how something looks and it shows you the picture it already holds.**
- **It learns pictures on its own.** If there is no picture for a subject, it finds one and keeps it for next time,
  without being told.
- **Never twice.** One subject owns one picture; a duplicate is detected and refused.
- **Never a screenshot.** UI and desktop captures are not image knowledge; the engine refuses them
  (a picture you attach and ask it to remember is the one exception).
- **The original file, not a preview.** A logo that exists as an SVG in a project is stored as that
  SVG, never as a rasterized PNG of it.

### 2.8 One shared Python environment

- **Packages are stored once, not once per tool.** Every tool, repo and app installs into the same environment, so
  you do not end up with five copies of the same library on your disk.
- **Removing one app leaves the others working.** Uninstalling takes away only what nothing else still needs.
- **It can install offline.** If the bundled wheels are present, nothing touches the network.
- **You can always see the state.** One command shows the environment, how much is installed and which app owns
  what.

### 2.9 Maintenance that heals itself

- **A quick count of what you have.** How many facts per topic and per shelf.
- **A rebuild whenever you want one.** The index is a working copy; your facts are the truth, and the index can be
  rebuilt from them at any time.
- **It repairs itself.** If an index file is ever damaged, the engine notices, sets the broken file aside for
  inspection and rebuilds from your plain-text facts. You do nothing; it just heals. Proven on purpose: the index
  was damaged two ways on a live-format copy and every fact came back, with the full test suite passing afterwards.
- **A format check for your facts** and a cleanup of leftovers from interrupted writes.

### 2.10 Your knowledge survives rough moments

- **Every fact is saved cleanly, all at once.** A fact is always either the old version or the new one - never
  half-written, never empty.
- **It is on your drive before it says so.** The disk confirms the write before the assistant reports success.
- **The honest worst case.** A blackout costs you the seconds since the last saved fact. It never costs you a fact.

### 2.11 Any assistant, one memory

- **Works with the assistants you already use.** MiniMax Code, OpenCode, Claude Code, Codex CLI, Cursor, Zed, the
  Strata harness - or any other assistant that speaks MCP.
- **Falls back to a command line** when MCP is not available.
- **Installs itself where the assistant lives.** The working instructions are written into the assistant's own
  instructions - by the assistant itself, while it installs - so the assistant and the tool can never contradict
  each other, and the user never pastes a thing.
- **One brain, many assistants.** Every client reads the same memory. Teach one, and they all know.

### 2.12 It moves with you, and the kit is disposable

- **Move the folder anywhere.** A single command puts everything back in place - the bundled runtimes, the browser
  binary, the Python environment and every skill link - so a moved memory is a working memory, not a broken one.
- **The kit folder can be deleted right after the install.** The installer copies the whole kit into your memory
  folder, so the folder you downloaded is not needed afterwards.
- **Update in one message.** Point the assistant at a newer kit and it finds your existing install, replaces the
  engine, refreshes the instructions and the skill, rebuilds the index, and **never touches your fact cards**.

### 2.13 Private by construction

- Nothing leaves the computer. The engine, the server and the automatic recall make no network calls.
- No account, no API key, no telemetry, no analytics, no licence server, no phone-home.
- The kit ships the engine, the contract, the installer and the documentation - and no data of the
  person who made it: the personal `user` and `policy` topics are left out, and the kit arrives empty
  apart from three example cards (the once-bundled starter library was removed 2026-12-23, owner rule:
  buyers build their own memory).
- Your facts are plain text in a folder you own. Copy it, back it up, move it, read it in any editor.

---

## 3. The sixteen tools your assistant gains

| Tool | What it lets the assistant do |
| --- | --- |
| `kb_search` | Find the facts that answer a question, plus the vendored framework docs. |
| `kb_learn` | Remember one new fact. |
| `kb_correct` | Replace a fact that turned out to be wrong. |
| `kb_profile` | Recall what it knows about you. |
| `kb_conflicts` | See the facts that currently hold two contradicting values. |
| `kb_resolve` | Settle a contradiction once you know the truth. |
| `kb_learn_skill` | Keep a reusable recipe as a skill it can follow on its own. |
| `kb_procedure_save` | Write down how a feature was built, in order, with the command that proves it. |
| `kb_procedure_find` | Find a recipe you already wrote down. |
| `kb_procedure_status` | Check whether the app has moved on since a recipe was written. |
| `kb_stats` | Count what you have, per topic. |
| `kb_reindex` | Rebuild the fast lookup from your facts. |
| `kb_capabilities` | List every tool, local skill and local binary available. |
| `kb_images` | Find the pictures already stored. |
| `kb_image_save` | Keep a picture of a subject so it can be shown from memory later. |
| `kb_env` | Manage the one shared Python environment. |

---

## 4. How it feels in one pass

```
you type a question
      |
      +--> the assistant recalls what is relevant, before it starts thinking
      |
      +--> it answers in its own voice, using what it knows about you and your projects
      |
      +--> what it learned along the way:
              +--> a fact it can use next week
              +--> a recipe it can repeat next month
              +--> a skill it can follow on its own
              +--> a picture it can show you later
```

Everything above happens locally, in milliseconds. Your facts are the truth; the fast index is only a rebuildable
copy of them.

---

## 5. System requirements

| Item | Requirement |
| --- | --- |
| **Node.js** | **22 or newer** - the engine uses Node's built-in SQLite with FTS5. The installer finds Node by itself, including a bundled `node.exe` shipped beside the destination folder. Free from nodejs.org - the big green LTS button. |
| **Python** | 3.10 or newer, **only** if you want the shared Python environment (`kb_env`). The engine itself does not need Python. |
| **Installer** | `install_kit.py` runs on Python 3.8+ and is executed by your assistant, not by you. |
| **OS** | Windows (developed and proven on Windows 10/11 x64), macOS and Linux. The paths are all relative, so the folder is portable. |
| **Disk** | The engine itself is about 3 MB of source. The index grows with your cards - roughly 8 MB per 750 cards on the reference database. Pictures are stored as files. Budget a few hundred MB for a large personal database with images. |
| **RAM** | None beyond normal use. The engine is a short-lived process; the search runs inside SQLite. |
| **GPU** | Not used. Not needed. |
| **Network** | Not needed after the install. The engine never calls out. |
| **Account / API key** | None. There is nothing to sign up for and nothing to pay for. |
| **Harness** | Any MCP-capable assistant for the full tool set; any harness with Node can use the CLI. The auto-recall hook needs a harness that supports a `UserPromptSubmit` hook (MiniMax Code, OpenCode, Claude Code and others do); the Strata harness gets the same automatic recall through the shipped plugin instead. |

---

## 6. Install and update, in one message each

**Install** - paste this into your assistant, pointing it at the kit folder:

```
Install the Knowledge Engine for me from the kit in this folder:

    PASTE_KIT_FOLDER_HERE

Open the INSTALL-INSTRUCTIONS.md inside the KnowledgeEngine folder in that
folder, and follow it. Do it all yourself - don't make me run commands.
```

The assistant finds Node, installs the engine into a memory folder you pick, registers the MCP server and the recall
hook, writes the contract into its own instructions, builds the index and **proves a search works** before claiming
success.

**Update** - unzip the newer kit and paste `AI-UPDATE-PROMPT.txt`. Your fact cards are never touched.

---

## 7. Honest limits of Version 1

- **Recipes point at files on one machine.** The kit ships the format and the tools, not other people's recipes.
- **No cloud, therefore no sync.** Two machines have two databases. The folder is easy to copy, but the engine does not
  merge them for you.
- **No GUI.** Everything happens through the assistant, the MCP tools or the CLI.
- **Single user, local.** There is no multi-tenant model and no sharing link.
- **Retrieval is lexical (FTS5), not semantic.** The trigram index handles code-shaped tokens; a concept with no shared
  words with the query will not be found by synonym - which is why cards are written as full, self-contained sentences
  rather than keywords.
- **The shared Python environment needs Python on the machine**, and a Windows venv has to be rebuilt after the folder
  is moved (one command does it).
- **The index is a derived artifact.** If you delete `kb.db`, it rebuilds from the cards. If you delete the cards, the
  index cannot help you.

---

## 8. Version 1 checklist

- [x] Local search engine with a code-token index, query routing and normalized ranking
- [x] 16 `kb_*` tools over an MCP server and a CLI
- [x] Automatic recall with gated, capped, non-repeating injection
- [x] One contract (`AGENTS.md`) shared by the kit, the skill and the assistant's instructions
- [x] Clean card writes, confirmed by the disk, with self-healing index shards
- [x] Conflict detection and explicit resolution
- [x] Recipes with version comparison and file-hash drift detection
- [x] Skill library with a categorized capability inventory
- [x] Picture memory with one-picture-per-subject de-duplication
- [x] Shared Python environment with per-app ownership and safe uninstall
- [x] Relocatable folder, disposable kit, one-command re-arm
- [x] Full guide, advertising page and these release notes

**Known open items for a later version:** semantic retrieval alongside the current search, an optional multi-machine
merge, and a read-only HTML report of the card library.
