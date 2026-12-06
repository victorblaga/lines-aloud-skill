# Lines Aloud Skill Setup

Follow these steps in order when asked to install the Lines Aloud skill, set up
the `lines-aloud-lesson` CLI, or connect a user's Lines Aloud account. Live
agent discovery entrypoints on Lines Aloud: `https://linesaloud.com/llms.txt`
and `https://linesaloud.com/.well-known/agent-skills/index.json`.

**Idempotency first:** Inspect existing skill symlinks, `lines-aloud-lesson` on
`PATH`, local aligner health, and `auth status` before overwriting anything. Skip
steps that are already working unless the user asks to reinstall or update.

## 1. Install the `generate-lesson` skill

Check whether a working `generate-lesson` skill is already installed for the
active harness. Otherwise install via `npx` if available, or fall back to the
zero-dependency `git clone` and symlink steps below.

**With `npx`:**

```sh
npx skills add victorblaga/lines-aloud-skill@generate-lesson
```

**Without `npx` (or from an existing checkout):**

Check whether the current directory is already a checkout of `lines-aloud-skill`
(`skills/generate-lesson/SKILL.md` exists). Otherwise, clone into
`~/.local/share/lines-aloud-skill` (or update an existing clone):

```sh
if [ -d "$HOME/.local/share/lines-aloud-skill/.git" ]; then
  git -C "$HOME/.local/share/lines-aloud-skill" pull --ff-only
else
  mkdir -p "$HOME/.local/share"
  git clone https://github.com/victorblaga/lines-aloud-skill.git "$HOME/.local/share/lines-aloud-skill"
fi
```

Symlink `<repo>/skills/generate-lesson` (which includes `references/` and
`agents/`) into the active agent's user skills directory. Do not replace an
unrelated custom directory that is not already a `generate-lesson` symlink
without asking first. If multiple harness directories already exist on the
machine, symlink into each present one so switching agents works without extra setup:

| Harness | Config check | Skill symlink target |
| --- | --- | --- |
| Claude Code | `~/.claude` | `~/.claude/skills/generate-lesson` |
| Codex / `.agents` | `~/.agents` | `~/.agents/skills/generate-lesson` |
| Cursor | `~/.cursor` | `~/.cursor/skills/generate-lesson` (or workspace `.cursor/rules/` if requested per-project) |
| Antigravity | `~/.gemini/config` | `~/.gemini/config/skills/generate-lesson` |

Example:

```sh
SKILL_SRC="$HOME/.local/share/lines-aloud-skill/skills/generate-lesson"
mkdir -p "$HOME/.claude/skills"
ln -sfn "$SKILL_SRC" "$HOME/.claude/skills/generate-lesson"
```

## 2. Install the standalone `lines-aloud-lesson` CLI

1. Verify Node **24 or newer** (`node -v`). If `node` is missing or older than
   v24, stop and give the user the exact Node 24+ install command for their OS.
2. Check whether `lines-aloud-lesson help` already works on `PATH`. If missing
   or updating, download and unpack the standalone CLI from
   `https://linesaloud.com/downloads/lines-aloud-lesson.zip` (or
   `<APP_URL>/downloads/lines-aloud-lesson.zip` if the user specifies a custom
   app URL):

```sh
mkdir -p "$HOME/.local/share/lines-aloud-lesson" "$HOME/.local/bin"
TMP_ZIP="$(mktemp "${TMPDIR:-/tmp}/lines-aloud-lesson.XXXXXX")"
curl -fsSL https://linesaloud.com/downloads/lines-aloud-lesson.zip -o "$TMP_ZIP"
unzip -oq "$TMP_ZIP" -d "$HOME/.local/share/lines-aloud-lesson"
chmod +x "$HOME/.local/share/lines-aloud-lesson/lines-aloud-lesson.mjs"
ln -sfn "$HOME/.local/share/lines-aloud-lesson/lines-aloud-lesson.mjs" "$HOME/.local/bin/lines-aloud-lesson"
rm -f "$TMP_ZIP"
```

Verify with `lines-aloud-lesson help`. If `~/.local/bin` is not on `PATH`, run
`"$HOME/.local/bin/lines-aloud-lesson"` for the remaining steps and tell the user
how to add `~/.local/bin` to their shell profile.

## 3. Verify local tools (`doctor`, `ffmpeg`, Docker, MMS-FA aligner)

Run:

```sh
lines-aloud-lesson doctor
```

- **`ffmpeg` and `ffprobe`:** If either reports `available: false`, stop or tell
  the user the exact package install command for their OS (`brew install ffmpeg`,
  `sudo apt install ffmpeg`, etc.).
- **Local MMS-FA aligner:** Check `localAligner` in the `doctor` output.
  - If `localAligner.available` is `true` (`status: "ready"`), reuse it.
  - Otherwise, if Docker (`docker.composeAvailable` and `docker.daemonAvailable`)
    is ready, locate the `aligner/` directory beside the installed
    `lines-aloud-lesson.mjs` binary and follow `aligner/README.md` to start the
    local loopback aligner:

    ```sh
    CLI_BIN="$(command -v lines-aloud-lesson || printf '%s' "$HOME/.local/bin/lines-aloud-lesson")"
    CLI_REAL="$(node -e 'console.log(require("fs").realpathSync(process.argv[1]))' "$CLI_BIN")"
    cd "$(dirname "$CLI_REAL")/aligner"
    docker compose up -d --build --wait --wait-timeout 1800
    ```

    Warn the user that the first build/startup downloads the ~1.26 GB Meta MMS-FA
    model and may take several minutes, then re-run `lines-aloud-lesson doctor`
    to confirm `localAligner.available: true` (`status: "ready"`).
  - If Docker is not installed or the daemon is not running yet, inform the user
    that Docker is required before aligning audio (not needed for account
    login) and continue to Step 4.

## 4. Connect the user's Lines Aloud account

Default app URL is `https://linesaloud.com` unless the user specifies another
`--app URL`.

1. Check existing credentials first:

   ```sh
   lines-aloud-lesson auth status --app https://linesaloud.com
   ```

   - If `connected: true` and both `context:read` and `lessons:import` scopes
     are present, keep the active connection and report it.
   - If a stale, `expired-or-revoked`, or partial-scope connection is stored,
     clear it first (`lines-aloud-lesson auth logout --app https://linesaloud.com`,
     or `auth clear --app https://linesaloud.com` if already revoked on the
     server) because `auth login` refuses to overwrite an existing saved entry.
2. Otherwise run `auth login` **in the background**: do not wait synchronously
   for it to exit first, because `auth login` keeps an in-memory PKCE
   `codeVerifier` and blocks polling for up to 10 minutes while waiting for
   browser approval (killing or timing out the command discards the pending
   login):

   - Run it with your harness's background process runner or redirect output to
     a temporary log (`--no-browser` on remote, container, or headless hosts):

     ```sh
     LOGIN_LOG="$(mktemp "${TMPDIR:-/tmp}/la-login.XXXXXX")"
     lines-aloud-lesson auth login --app https://linesaloud.com >"$LOGIN_LOG" 2>&1 &
     LOGIN_PID=$!
     ```

   - Wait 1–2 seconds, read `$LOGIN_LOG`, and present the printed
     `/connect/cli?...` approval URL and verification code to the user right
     away while keeping `$LOGIN_PID` alive so they can sign in and click
     **Approve** in their browser.
   - Once approved and `$LOGIN_PID` exits `0`, remove `$LOGIN_LOG`.
3. Verify the saved connection:

   ```sh
   lines-aloud-lesson auth status --app https://linesaloud.com
   ```

## 5. Hand off to lesson authoring

Once installed and connected, follow
[`skills/generate-lesson/SKILL.md`](skills/generate-lesson/SKILL.md) to
interview the learner or adapt source material, generate vocabulary/audio, align
timing, pack the lesson ZIP, and import it privately into Lines Aloud. Never
store API keys or connection tokens inside lesson workspaces or shell arguments.

**No local text LLM API calls:** Always author lesson scripts, translations,
contextual lexicons, and recall hints directly in your own agent subscription
session. Never call `GEMINI_API_KEY`, `GOOGLE_API_KEY`, or Vertex AI text
generation endpoints for authoring, backfills, or vocabulary. Reserve cloud TTS
(`gemini-3.8-flash-tts` or another configured speech provider) strictly for
explicitly approved audio rendering with an explicit budget.
