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
Lines Aloud lesson credits, so local workflows can take generous multi-turn
interview depth, full island recombination, and careful revision passes.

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

- `context:read` for selected-language level, up to `150` recorded personal
  facts, active friction items (`recentFriction`), islands (plus optional
  detailed `islandExtension` snapshots via `context --island ID`), lesson
  summaries with practice, review, `relearning`, and `unlocked` status, and
  profile defaults (`voiceDefaults` and `learner.grammarGender`).
- `lessons:import` for adding complete private lessons (`0` lesson credits).

The CLI saves the token in protected config outside lesson workspaces, bound to
the exact app origin. Use `auth status` to check it and `auth logout` to revoke
it (you can also revoke connections in Settings). Pre-created API tokens can
still be supplied through `auth set --app URL --token-stdin`, never as a command
argument. Tokens expire and can be revoked; they grant no Studio, public
publication, account management, or practice-recording permissions.

The agent discovers your saved connection with `auth status`, reads your level
and learning context (`context --app URL --language CODE [--island ID] --output
FILE`), prepares the lesson locally (including optional `paragraphs[].gist` beat
summaries for prepared format v2), then imports it privately by default at zero
app credit cost. It returns the lesson title and app link while keeping the ZIP
as a backup. New lessons join a relevant existing language island, or
create/reuse one named for the lesson's topic with `import --island-title
"TITLE"`. Ask for an unassigned lesson to omit grouping, or a ZIP only / no
upload to keep the work local. Multiple saved apps require an explicit choice; a
read-only connection cannot upload. ZIPs exclude credentials, source interviews,
and private provider-operation files. Authoring uses that context and the
selected workspace, not an application checkout or an old local database.
Vocabulary is saved in validated, resumable sentence batches; an approved draft
continues through recording and delivery.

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
Gemini lessons automatically use your profile's `voiceDefaults` pairing,
defaulting to Orus and Kore when no profile defaults exist. Monologues use only
`voices.primary`. Choose voices using actual language support and listening
preferences; do not assume a subscription grants API credentials or credits.
See [speech choices](skills/generate-lesson/references/speech.md) and
[workspace examples](skills/generate-lesson/references/workspace.md).

First-use setup helps choose speech: Gemini via an API key or existing Google
Cloud login, another configured provider, or no-key online `edge-tts` / existing
audio. Edge speech is an optional external recording source; Google is not
required. The agent checks local alignment prerequisites before recording.
