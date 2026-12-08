# Workspace files

## Connected context (`context`)

When connected with `context:read`, fetch learner state before drafting:

```sh
lines-aloud-lesson context --app URL --language CODE [--island ID] --output FILE
```

The command writes JSON with `0600` permissions using exclusive creation (`wx`),
so pass a new output path (or remove an existing file first). Key
`AgentLessonContext` fields returned by `GET /api/agent/context`:

- `version` (`1`), `capturedAt`, `language` (including `romanization` config),
  `baseLanguage`, `baseLanguageByTarget?`
- `learner` (`{ name, gender, grammarGender?, vocabPace?, lessonTitleLanguage? }`),
  `partner` (`{ name? }`), `voiceDefaults` (`{ learner, partner, source }`),
  where `vocabPace` is `"tight" | "balanced" | "rich"` (defaults to `"tight"`
  when the pair crosses language families or the target adds a tonal system or
  non-European script the base language does not share, and `"balanced"`
  otherwise) and `lessonTitleLanguage` is `"auto" | "base" | "target"`
- `level`, `calibration` (when building a learner's first opening pack with no
  prior lessons yet, plan a `5`-lesson sequence unless asked for one lesson)
- `personalFacts`: up to `150` durable facts shared account-wide across all
  target languages, kept oldest-first (`<= 1000` chars each; inspect
  `limits.personalFacts`)
- `coreVocabulary`: up to `80` vocabulary items (`{ form, surface, lemma?,
  meaning?, lessonCount }`) from prior in-library lessons, whether opened or not
- `studiedVocabulary`: up to `150` items in the same shape, limited to lessons
  with a listen or practice; the known-word list at `A0–A1`
- `recentFriction`: up to `3` active decayed trouble spots (`score >= 1.5`,
  14-day half-life, 30-day expiry) with `{ key, label, kind, meaning?, score,
  lastHardAt, lastSeenAt }`
- `islands`: up to `100` owned islands (`{ id, title, description }`)
- `islandExtension` (returned when `--island ID` is passed for an owned island
  in that language): `{ islandId, title, description, languageCode, totalUnits,
  omittedLessonCount, stageCounts: { mastered, recalled, building, new },
  lessons, recombinationPool }`. `lessons` samples up to `16` units (first `4`
  plus latest `12` when `totalUnits > 16`) with `{ id, sequence, title,
  description, level, kind, sentenceCount, stage, beatGists? }`.
  `recombinationPool` holds up to `36` familiar items from up to `8` prioritized
  units (`mastered`, then `recalled`, then `building`, then `new`) with
  `{ text, meaning, kind: "expression" | "grammar" | "word", countingForm?,
  stage }`.
- `lessons`: up to `100` `AgentLessonSummary` rows with `{ id, title, islandId,
  level, listenCount, practiceCount, confidentlyClosed, recallDueAt,
  remedialListen, lowRetentionListen, relearning?, unlocked? }`.
- `limits`: `{ islands, lessons, personalFacts }` truncation metadata.

## Workspace initialization and `draft.json`

Author all lesson scripts, translations, `lexicon.json` entries, and recall
`hints` directly in your agent subscription session. Never call `GEMINI_API_KEY`,
`GOOGLE_API_KEY`, or Vertex AI text generation endpoints during local workspace
authoring; reserve cloud TTS (`gemini-3.8-flash-tts`) strictly for explicitly
approved audio rendering.

Run `init` first. Keep the generated `workspace.json` version, bundle ID and
creation time. Its language, level and method must agree with the draft. Use
full language names for a readable import preview (`--language-name Croatian
--base-name English` at initialization). Do not add credentials or app account
IDs to this file.

`draft.json` is an untimed lesson. Here is a small conversation showing the
required structure and optional `titleBase` / `titleTarget`, `paragraphs`, and
`learnerGrammarGender` fields; a normal lesson contains more material:

```json
{
  "title": "Kava nakon posla",
  "titleBase": "Coffee after work",
  "titleTarget": "Kava nakon posla",
  "description": "Arranging a coffee with a friend.",
  "kind": "dialogue",
  "method": "conversation",
  "speakers": {
    "partner": "Ana", "learner": "Victor",
    "partnerGender": "female", "learnerGender": "male",
    "learnerGrammarGender": "masculine"
  },
  "paragraphs": [
    { "id": "p1", "gist": "Deciding to grab coffee after work" }
  ],
  "voices": { "primary": "Orus", "secondary": "Kore" },
  "sentences": [
    { "id": "s1", "paragraph": "p1", "speaker": "Ana", "turnRole": "prompt",
      "text": "Idemo na kavu?", "translation": "Shall we get coffee?" },
    { "id": "s2", "paragraph": "p1", "speaker": "Victor", "turnRole": "response",
      "text": "Može, imam vremena.", "translation": "Sure, I have time." },
    { "id": "s3", "paragraph": "p1", "speaker": "Victor", "turnRole": "response",
      "text": "Danas sam slobodan. Idemo odmah.",
      "translation": "I am free today. Let’s go now." }
  ]
}
```

Use unique stable sentence IDs. Supply dual titles via `titleBase` (in the
learner's base language) and `titleTarget` (in the target language) alongside
`title` (matching `lessonTitleLanguage`: `"auto" | "base" | "target"`). Paragraph
IDs must be contiguous: once a new
paragraph starts, do not return to an earlier one. Optional `paragraphs: [{ id,
gist }]` (`<= 12` beats recommended, schema max `100`; `gist` `1..200` chars)
carries concise `4–10` word learner-base-language summaries per beat (`p1..p5`,
or `p1..p3` at `A0`, `A1`, and `Short`), powering 3-pass Lag shadow beats
(`Blind flow` relies on `gist`) and Keep beat recall; every `paragraphs[].id`
must be unique and match at least one sentence's `paragraph` ID. In
`conversation` (`A0–C2`), start a new beat only at a clean speaker-turn boundary
so consecutive entries by one speaker stay in the same beat.

Every dialogue (`kind: "dialogue"`) requires distinct non-empty
`speakers.learner` and `speakers.partner` names, both speakers represented in
`sentences`, and distinct `voices.primary` (learner) and `voices.secondary`
(partner). Every dialogue row names one of those mapped speakers and uses that
person's fixed role (`"prompt"` for partner, `"response"` for learner),
including their questions. Optional `speakers.learnerGrammarGender` accepts
`"masculine"`, `"feminine"`, or `"neutral"` (use `"neutral"` when the learner
prefers neutral agreement rather than coercing to masculine). For a monologue
(`kind`/`method` equal to `"monologue"`), use only `draft.voices.primary`, omit
`speaker` and `turnRole` on every sentence, and either omit `speakers`
completely or keep `speakers` with a non-empty `speakers.learner` name
(customizing `init --method monologue`'s default learner name when known) and
optional `speakers.learnerGrammarGender` while omitting `partner` and
`partnerGender` (`lessonDraftSchema` requires any present `speakers.learner` to
be non-empty).

`method` defaults to `"conversation"` across `A0–C2` (or `"monologue"` when
explicitly chosen or preserved from a 1-speaker `keep` source). Legacy `"cups"`
workspaces remain readable for compatibility, while new lessons always use
`"conversation"` or `"monologue"` with only the documented draft fields above.
Consecutive same-speaker turns in `"conversation"` follow the level's discourse rhythm:
`1–2` learner sentences after each of the partner's `3` short lines at `A0`, `1–2` short
sentences/turn at `A1–A2`, `1–3` at `B1`, and `1–4` at `B2–C2` (`max 2` short
sentences/turn in `Short` quick mode at `A1–C2`).

The CLI does not write content or invent timings. Never put `start`, `end` or
`matchConfidence` into the draft.

Run `tokens DIR --pending --limit 5` after writing the draft. It emits token indices and the exact
24-character sentence hash for the current text plus translation. `lexicon.json`
maps every sentence ID to `{ "sentenceHash": "...", "lexicon": {...} }`.
For the first example above, a complete entry has this shape:

```json
{
  "s1": {
    "sentenceHash": "2aa959302f22062ff5402ae0",
    "lexicon": {
      "sentenceId": "s1",
      "words": [
        { "i": 0, "gloss": "shall we go", "lemma": "ići", "countingForm": "ići", "pos": "verb",
          "form": "1st person plural present" },
        { "i": 1, "gloss": "for", "lemma": "na", "countingForm": "na", "pos": "preposition",
          "form": "with accusative", "exprIds": ["coffee"] },
        { "i": 2, "gloss": "coffee", "lemma": "kava", "countingForm": "kava", "pos": "noun",
          "form": "accusative singular", "exprIds": ["coffee"] }
      ],
      "expressions": [
        { "id": "coffee", "kind": "lexical", "indices": [1, 2], "canonical": "na kavu", "countingForm": "na kavu",
          "meaning": "for a coffee" }
      ],
      "hints": [{ "indices": [1, 2] }]
    }
  }
}
```

And an example Croatian `"grammar"` entry for a periphrastic verb tense (`"Jučer sam došao."` -> helper `sam` + participle `došao`):

```json
{
  "words": [
    { "i": 0, "gloss": "yesterday", "lemma": "jučer", "countingForm": "jučer", "pos": "adv.", "form": "temporal adverb" },
    { "i": 1, "gloss": "past helper (1st sg.)", "lemma": "biti", "countingForm": "biti", "pos": "aux.", "form": "present enclitic auxiliary", "exprIds": ["came"] },
    { "i": 2, "gloss": "came", "lemma": "doći", "countingForm": "doći", "pos": "verb", "form": "masc. sg. past participle", "exprIds": ["came"] }
  ],
  "expressions": [
    { "id": "came", "kind": "grammar", "indices": [1, 2], "canonical": "doći", "countingForm": "doći", "meaning": "came (1st sg. past)" }
  ],
  "hints": [{ "indices": [1, 2] }]
}
```

This hash matches the exact first example; use `tokens` for your own draft and
add complete entries for every other sentence. Cover every token in order; do not omit function words or tense/mood helpers. Each
word requires a contextual gloss (gloss helper clitics by role such as `"past helper (1st sg.)"`, not as pronouns like `"I"`), lemma, completely plain original-script `countingForm`,
part of speech and grammatical form. Keep `countingForm` free of grammar labels,
gender/aspect tags, pronunciation annotations, parentheses, and `/` tags (for
example, write `uzeti` or `kava`, never `uzeti (pf. / uzimati)` or `kava (f.)`).
Existing older lessons without this field remain readable; always supply it
when authoring new vocabulary or repairing existing vocabulary metadata.
Expressions require unique local IDs, `"kind": "lexical"` or `"kind": "grammar"`,
sorted token indices, a canonical form, their clean `countingForm` and contextual
meaning. Only `"kind": "lexical"` (or omitted `kind`) counts as an expression
in practice statistics: use it solely for true dictionary multi-word units
(intrinsic reflexives/phrasals stopping at any governed preposition, fixed
connectors, genuine idioms) and include compound-tense auxiliaries inside that
single lexical entry instead of adding a redundant grammar entry. Validation
rejects single-word non-CJK `countingForm` values tagged `"kind": "lexical"`. Use
`"kind": "grammar"` for periphrastic verb tenses (`sam došao` -> `"doći"`) or
discontinuous helper particles (`…一点`); those count as their separate
constituent words in `words[]`, never as expressions. Never merge free
arguments/objects, whole clauses, copula + free predicate, modal/aspect verb +
verb, literal verb + object, or ordinary preposition + noun phrases into
`expressions`. Keep one `…` per variable
slot in a construction's counting form, without argument-case or grammar labels.
Shared and split entries may overlap. A word's
optional `exprIds` must name entries containing that word's index; indices
alone also link an entry. Do not attach stale lexicons to changed content
by copying a new hash without reviewing the words and expressions.

Write a batch file in that same sentence-ID-to-entry map shape, then run
`lexicon merge DIR --file BATCH.json`. The CLI checks every entry against the
current draft before saving any of them and retains existing completed rows.
`tokens DIR --pending --limit 5` then returns the next unfinished batch; changed
text/translations and invalid rows are pending too. `sentenceCount`,
`completeCount` and `remainingCount` describe the whole draft, even when only
five sentences are returned. Keep batching until none remain, then validate.

## Languages with readings

The selected-language context's `language.romanization` is authoritative:
`{ "scheme": "pinyin", "label": "Pinyin" }`, with optional `variety` for a
chosen spoken variety. `workspace.json` stores the same shape under
`targetLanguage.romanization`. `init --language zh` selects pinyin automatically.
For another agreed convention, use `--romanization-scheme ID
--romanization-label NAME`, and `--variety NAME` where applicable. Arabic
requires both an agreed convention and spoken variety. Reuse the saved setup;
workspace flags do not change the connected learner's language settings, and
an import must agree with those settings.

Add a reading to each draft sentence using the exact original as `sourceText`:

```json
{
  "id": "s1", "paragraph": "p1",
  "text": "我喜欢喝茶。", "translation": "I like drinking tea.",
  "romanization": {
    "scheme": "pinyin", "text": "Wǒ xǐhuan hē chá.",
    "sourceText": "我喜欢喝茶。"
  }
}
```

This example omits dialogue speaker fields only for brevity; retain them in a
dialogue draft. Run `tokens` after authoring the draft. Its `sourceText`, exact
token surfaces, indices and `romanization` configuration describe the material
to annotate; `romanizationRequired` identifies required readings. Carry the
reported `tokenizerVersion` into the lexicon: configured romanized lessons
always use `tokenizerVersion: 2`, including Mandarin. This version preserves
combining marks within tokens. Do not split vocalized Arabic or Mandarin words
independently of the CLI's indices. Existing lessons without a reading
configuration retain their legacy indexing.

For that Mandarin sentence, the batch entry's `lexicon` has this shape. Keep the
`sentenceHash` returned by `tokens` in its surrounding entry as above:

```json
{
  "sentenceId": "s1",
  "tokenizerVersion": 2,
  "words": [
    { "i": 0, "gloss": "I", "lemma": "我", "countingForm": "我", "pos": "pronoun", "form": "subject",
      "romanization": { "scheme": "pinyin", "text": "wǒ", "sourceText": "我" } },
    { "i": 1, "gloss": "to like", "lemma": "喜", "countingForm": "喜", "pos": "bound morpheme", "form": "first character of 喜欢",
      "romanization": { "scheme": "pinyin", "text": "xǐ", "sourceText": "喜" } },
    { "i": 2, "gloss": "joy", "lemma": "欢", "countingForm": "欢", "pos": "bound morpheme", "form": "second character of 喜欢",
      "romanization": { "scheme": "pinyin", "text": "huan", "sourceText": "欢" } },
    { "i": 3, "gloss": "to drink", "lemma": "喝", "countingForm": "喝", "pos": "verb", "form": "uninflected",
      "romanization": { "scheme": "pinyin", "text": "hē", "sourceText": "喝" } },
    { "i": 4, "gloss": "tea", "lemma": "茶", "countingForm": "茶", "pos": "noun", "form": "object",
      "romanization": { "scheme": "pinyin", "text": "chá", "sourceText": "茶" } }
  ],
  "groups": [
    { "indices": [1, 2], "gloss": "to like", "lemma": "喜欢", "countingForm": "喜欢", "pos": "verb", "form": "uninflected",
      "romanization": { "scheme": "pinyin", "text": "xǐhuan", "sourceText": "喜欢" } }
  ],
  "expressions": [],
  "hints": [{ "indices": [1, 2] }, { "indices": [3] }]
}
```

Literal verb-plus-object combinations such as `"喝茶"` are regular syntax, not
expressions, and multi-character single words (`喜欢`) belong in `groups`. For a
true Mandarin construction frame such as `"和…一起"` in `"我和朋友一起喝茶。"`,
tag it with `"kind": "lexical"` and use a Unicode ellipsis `…` per slot in both
`canonical`/`sourceText` (when displaying the pattern) and `countingForm`:

```json
{
  "id": "together-with",
  "kind": "lexical",
  "indices": [1, 4, 5],
  "canonical": "和…一起",
  "countingForm": "和…一起",
  "meaning": "together with",
  "romanization": { "scheme": "pinyin", "text": "hé…yìqǐ", "sourceText": "和…一起" }
}
```

`groups` defines whole words spanning two or more contiguous token indices;
groups must be sorted and cannot overlap. Each group also carries its own clean
`countingForm`, representing the whole word rather than its character count.
Retain their underlying `words` as
the displayed constituent breakdown. Uncovered tokens use their own word
entry, so do not duplicate them as singleton groups. Group `sourceText` is the
exact original surface spanning its indices, including any marks or separators;
word `sourceText` is its exact token surface. Expression `sourceText` equals
its displayed `canonical`, which can differ from the sentence's inflected form.
Every reading's scheme must match the language setup. Author all required
readings before validation; do not copy a new `sourceText` onto an old reading
to bypass staleness checks.

The CLI packages lessons containing `paragraphs` (`beatGists`), readings
(`romanization` or `groups`), `countingForm`, expression `kind`, or `hints` as
prepared format **v2** (`manifest.version: 2`, carrying `paragraphs` from
`draft.json` through `align` into `lesson.json`); older v1-only readers cannot
import v2 bundles. Keep using the CLI's validation and packing rather than
changing a bundle version or manifest by hand. Lessons omitting readings,
`paragraphs`, `hints`, and counting/kind metadata retain the **v1** contract
(`manifest.version: 1`).

Author `"hints": [{ "indices": [...] }, ...]` on every `lexicon` entry (`0..2`
entries in schema; supply `1–2` when `tokens.length >= 2` and `[]` when
`tokens.length <= 1`; used for both `Produce & recall` cues and the `Key cues`
pass of 3-pass Lag shadow). Validation enforces:

- Each entry is strictly `{ "indices": [...] }` with non-empty, strictly
  ascending 0-based token indices (`0 <= i < words.length`).
- Entries are disjoint across `hints[0]` and `hints[1]` and leave at least one
  token unrevealed (`union(hints).size < words.length`).
- A hint never splits a multi-character `groups` entry unless a single group
  covers the entire sentence.

Run `validate DIR` before audio work. After `audio --file` or `render`, run
`align` against the local CPU MMS-FA loopback service (`16 kHz` forced alignment
with `48 kHz` zero-crossing snapping) using exact audio bytes and
`draft.sentences[].text` to generate `alignment-input.json`, `alignment.json`,
and timed `lesson.json` (keeping `draft.json` untimed). Inspect `report`
(`warnings`, `lowConfidenceIds`, `matchedFraction`) and check beginning,
middle, and end audio boundaries before running `validate DIR --ready` and
`pack DIR --output FILE.zip`. All authoritative export files are selected by the
CLI; never add `.local`, source interviews, credentials or provider response
files to the ZIP yourself.
