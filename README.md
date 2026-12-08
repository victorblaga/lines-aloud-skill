# Lines Aloud generation skill

Create language lessons with your own local agent and import complete private
lessons into Lines Aloud. This repository contains the reusable skill using
the open `SKILL.md` format for Claude Code, Codex, Cursor, Antigravity, and
other compatible agents with shell access.

The agent interviews you or adapts source material and writes the lesson and
contextual vocabulary. The standalone Lines Aloud CLI handles speech,
alignment, validation, ZIP packaging, and optional app access. Text uses your
agent's own model access; speech uses your local credentials or an existing
recording. Authoring through the CLI and importing prepared lessons spend **0**
Lines Aloud lesson credits.

## Quick setup

Paste this prompt into Claude Code, Codex, Cursor, Antigravity, or any
shell-capable coding agent:

```text
Read https://github.com/victorblaga/lines-aloud-skill and follow AGENTS.md to install the Lines Aloud skill and CLI, then connect my https://linesaloud.com account.
```

The agent follows [AGENTS.md](AGENTS.md) to install the skill, download the
standalone CLI from `https://linesaloud.com`, verify `ffmpeg`/Docker via
`doctor`, and open a browser approval link so you can connect in one click.

Or install the skill directly with `npx` (then follow [AGENTS.md](AGENTS.md)
Steps 2–4 for the CLI and optional account connection):

```sh
npx skills add victorblaga/lines-aloud-skill@generate-lesson
```

## Manual install

Without `npx`, copy or symlink the entire `skills/generate-lesson` folder,
including references:

| Harness | Location | Invocation |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/generate-lesson/` | `/generate-lesson` |
| Codex | `~/.agents/skills/generate-lesson/` | `$generate-lesson` |
| Cursor | `~/.cursor/skills/generate-lesson/` | Skill / rules |
| Antigravity | Project `.agents/skills/generate-lesson/` or global `~/.gemini/config/skills/generate-lesson/` | `/generate-lesson` |
| Other compatible agents | Their documented skills directory | Their skill selector |

For example, install without replacing an existing skill:

```sh
git clone https://github.com/victorblaga/lines-aloud-skill.git ~/.local/share/lines-aloud-skill
mkdir -p ~/.agents/skills
ln -sfn "$HOME/.local/share/lines-aloud-skill/skills/generate-lesson" ~/.agents/skills/generate-lesson
```

Optional `agents/openai.yaml` supplies Codex UI metadata; the workflow has no
Codex-only runtime. Live discovery entrypoints:
`https://linesaloud.com/llms.txt` and
`https://linesaloud.com/.well-known/agent-skills/index.json`.
Current harness skill documentation:
[Codex](https://learn.chatgpt.com/docs/build-skills),
[Claude Code](https://code.claude.com/docs/en/skills),
[Antigravity](https://antigravity.google/docs/skills).

## CLI and alignment

Download the compatible standalone CLI directly:

```text
https://linesaloud.com/downloads/lines-aloud-lesson.zip
```

(Pass `--app URL` to point at a custom Lines Aloud deployment instead of
`https://linesaloud.com`.)

Extract it and run `node /path/to/lines-aloud-lesson.mjs help`, then `doctor`.
It requires Node 24+ and host `ffmpeg`/`ffprobe`. `doctor` checks Docker,
Compose, daemon access, and compatible aligner readiness. The download includes
the local MMS-FA aligner source and portable Docker setup in
`aligner/README.md`, including the first model download and persistent cache. A
copied workspace can adopt existing audio, align, validate, and pack without an
app account or paid model call once the local tools/model are installed.

This public repository contains instructions and format examples. Lines Aloud
distributes the compatible CLI bundle directly; it does not need to expose its
private server implementation or learner data.

## Optional app connection

Run:

```sh
lines-aloud-lesson auth login --app https://linesaloud.com
```

Sign into Lines Aloud in your browser, check the account and matching
connection code, then approve. On a remote or headless machine use
`--no-browser` and open the printed link yourself. Requested scopes:

- `context:read` for selected-language level, vocabulary pace (`vocabPace`),
  title display preference (`lessonTitleLanguage`: `auto | base | target`), up
  to `150` recorded personal facts (shared account-wide across all target
  languages), `coreVocabulary` and `studiedVocabulary` (`form` entries with
  `lessonCount`), recent trouble spots, islands (plus detailed per-island history and vocabulary
  via `context --island ID`), lesson practice and review status, and profile
  voice and grammar defaults.
- `lessons:import` for adding complete private lessons (`0` app lesson credits).

The CLI saves the token in protected config outside lesson workspaces, bound to
the exact app origin. Use `auth status` to check it and `auth logout` to revoke
it (you can also revoke connections in Settings). Pre-created API tokens can
still be supplied through `auth set --app URL --token-stdin`, never as a command
argument. Tokens expire and can be revoked; they grant no Studio, public
publication, account management, or practice-recording permissions.

The agent discovers your saved connection with `auth status`, reads your level
and learning context (`context --app URL --language CODE [--island ID] --output
FILE`), prepares the lesson locally, then imports it privately by default. It
returns the lesson title and app link while keeping the ZIP as a backup. New
lessons join a relevant existing language island, or create/reuse one named for
the lesson's topic with `import --island-title "TITLE"`. Ask for an unassigned
lesson to omit grouping, or a ZIP only / no upload to keep the work local.
Multiple saved apps require an explicit choice; a read-only connection cannot
upload. ZIPs exclude credentials, source interviews, and private
provider-operation files. Authoring uses that context and the selected
workspace, not an application checkout or an old local database. Vocabulary is
saved in validated, resumable sentence batches; an approved draft continues
through recording and delivery.

## Lesson design across `A0–C2`

New dialogues use `method: "conversation"` across every CEFR level (`A0–C2`),
or `"monologue"` when explicitly requested or preserved from a 1-speaker `keep`
source (legacy `"cups"` workspaces remain readable for compatibility). For a
learner's first Studio sequence (no prior lessons yet), aim for a cohesive
`5`-lesson opening pack unless the learner asks for one lesson. Every level defaults to
`Standard` length, with an opt-in `Short` quick mode (~12 lines, `2–3` beats,
max `2` sentences/turn) at `A1–C2`. Lessons above `A1` stay short enough to
recall in one sitting; higher levels grow through turn length and richer
conversational moves, not more lines. `learner.vocabPace` (`"tight" | "balanced"
| "rich"`) sets only the new-item budget, defaulting to `"tight"` when the pair
crosses language families or the target adds a tonal system or non-European
script the base language does not share:

| Level | Discourse tier | Standard (sentences · beats) | Short (`A1–C2` opt-in) | New items in Standard (balanced / tight / rich) | Per-line cap | Turn rhythm & style |
| --- | --- | --- | --- | --- | --- | --- |
| `A0` (`absolute_beginner`, `unknown`) | Core 100 Style Personal Micro-Dialogue | `8–10` (def `9`, `3` beats) | N/A | `2–3` (max `3` per lesson, personal words included; built from `studiedVocabulary`) | `<= 6` / `<= 8` / `<= 10` | partner speaks exactly `3` short lines from known words; learner answers `1–2` lines each; every new word `3×`, about `10–15` different words; first lesson = first meeting with starter words + at most `1` personal word |
| `A1` | Anchored Short Exchange | `10–13` (def `12`, `3` beats) | `8–10` (def `10`, `2–3` beats) | `4–6` / `3–4` / `4–6` (personal words included; built from `studiedVocabulary`) | stage caps: early `<= 6–7` / `<= 9` / `<= 12`, rising to late `<= 8–10` / `<= 14` / `<= 19` | turns mostly alternate in 1 coherent scene; each new word `2×+`; stage grammar ramp (present → simple past → plans and comparisons), zero idioms |
| `A2` | Guided Everyday Conversation | `12–16` (def `14`, `3–4` beats) | `10–13` (def `12`, `2–3` beats; new `4–6` / `3–4` / `5–7`) | `5–7` / `4–6` / `6–8` | typology caps below | `1–2` sents/turn in 1 scene; what happened, simple plans, reasons or preferences; each new item `2×+` |
| `B1` | Connected Everyday Conversation | `14–18` (def `16`, `4–5` beats) | `10–13` (def `12`, `2–3` beats; new `5–7` / `4–5` / `6–8`) | `6–9` / `5–7` / `8–11` | typology caps below | `1–3` sents/turn (`max 2` short); a practical hiccup, short past experience, brief opinion with a reason; each new item `2×+` |
| `B2` | Natural Everyday Nuance | `16–20` (def `18`, `4–5` beats) | `10–14` (def `12`, `2–3` beats; new `5–8` / `4–6` / `6–9`) | `7–10` / `6–8` / `9–12` | typology caps below | `1–4` sents/turn (`max 2` short); positions, hedging, negotiation, misunderstandings, trade-offs; new expression chunks `2×`, a single word may appear `1×` |
| `C1` | Colloquial Precision & Sparring Partner | `16–20` (def `18`, `5` beats) | `10–14` (def `12`, `2–3` beats; new `5–8` / `4–6` / `6–9`) | `7–10` / `6–8` / `9–12` | typology caps below | `1–4` sents/turn (`max 2` short); socially delicate moves, softening, anecdote timing; new items `1–2×` |
| `C2` | Colloquial Precision & Sparring Partner | `16–20` (def `18`, `5` beats) | `10–14` (def `12`, `2–3` beats; new `5–8` / `4–6` / `6–9`) | `6–9` / `6–8` / `9–12` | typology caps below | `1–4` sents/turn (`max 2` short); banter, irony, persuasion, quoting people, self-corrections; new items `1–2×` |

`A2–C2` per-line caps by typology (`A2/B1/B2/C1/C2`; aim for most lines around
three quarters of the cap and rewrite any line more than `30%` over):

- Romance and Germanic (English, German, Spanish, Italian, Portuguese, Romanian,
  Dutch, Scandinavian languages): `10/11/12/14/15` words.
- Slavic and Greek (Croatian, Russian, Czech, Polish, Ukrainian, other Slavic
  and Baltic languages, Greek, Albanian): `9/10/11/12/13` words.
- Agglutinative and clitic-fused (Turkish, Finnish, Hungarian, Korean, Arabic,
  Estonian, Basque, Hebrew, Swahili): `8/9/10/11/12` space-separated tokens.
- Analytic (French, Hindi, Tagalog, Vietnamese, Indonesian/Malay, Persian,
  Urdu): `11/12/13/15/16` space-separated tokens.
- Unspaced (Thai, Lao, Burmese): `11/12/13/15/16` word segments.
- Hanzi (Mandarin, Cantonese): `15/17/20/23/25` Hanzi.
- Kana and kanji (Japanese): `20/22/24/26/28` characters.

At `A2–C2`, reuse at least `3` (`A2`), `4` (`B1`) or `5` (`B2–C2`) items from
the learner context where they fit, taking friction items first, then
target-island items, then still-shaky known items; skip poor fits. In a pack of
`4` or more at `A1–C2`, the last lesson is a consolidation scene (at most `2`
new items) unless the learner chooses otherwise. At every level, follow the
recorded variety and keep one form of address per speaker all lesson; at
`A2–C2`, follow the language's per-level milestones and spoken markers.

See [authoring rules](skills/generate-lesson/references/authoring.md) for
level-aware monologues, reuse-pool details, and reading/vocabulary annotation
rules.

## Try it

Ask your agent: “Use generate-lesson to interview me about describing my job in
Croatian at B2. Let me develop connected answers, use natural everyday speech,
and show me the draft before audio. Use my chosen speech provider with an
explicit budget, then add the finished lesson to my connected Lines Aloud account.”

Existing text and recordings are supported too. Honor explicit requests to
preserve an original rather than adapting it into a new dialogue.

The CLI supports local Gemini, OpenAI Realtime, and official Azure Speech, plus
audio from other available tools. An explicit `--env-file PATH` loads your own
API keys locally; app login and speech credentials are separate. Two-speaker
Gemini lessons automatically use your profile's saved voice pairing, defaulting
to Orus and Kore when no profile defaults exist. Monologues use only a primary
voice. Choose voices using actual language support and listening preferences; do
not assume a subscription grants API credentials or credits.
See [speech choices](skills/generate-lesson/references/speech.md) and
[workspace examples](skills/generate-lesson/references/workspace.md).

First-use setup helps choose speech: Gemini via an API key or existing Google
Cloud login, another configured provider, or no-key online `edge-tts` / existing
audio. Edge speech is an optional external recording source; Google is not
required. The agent checks local alignment prerequisites before recording.
