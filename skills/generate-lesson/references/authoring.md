# Spoken lesson authoring

Use these rules for new drafts, requested adaptations and contextual vocabulary
going forward; leave previously recorded lessons untouched unless a revision is
requested. An approved draft stays approved; continue its unfinished preparation
and delivery without silently rewriting it. When faithful preservation (`keep`)
is requested on a supplied source transcript, preserve the supplied wording and
auto-detect whether the source is a 1-speaker monologue (`kind: "monologue"`,
`method: "monologue"`, primary voice only, no `speaker`/`turnRole`) or a
2-speaker dialogue (`kind: "dialogue"`, `method: "conversation"` when at least
two lines carry speaker labels like `Name: ...` from two distinct speakers,
ignoring timestamps or URLs; strip speaker prefixes from `text` and assign
explicit `speaker` and `turnRole` per sentence).

## Everyday register

Every sentence must pass the “Say It Tomorrow” test: a native speaker would say
it in the practical situation, and the learner could reuse it tomorrow, perhaps
by swapping one word. Match vocabulary and syntactic density to the target
level:

- **`A0–A1`:** high-frequency concrete words and complete everyday frames only;
  zero idioms, slang, or conversational fillers.
- **`A2`:** plain everyday words and basic spoken connectors (*because*, *when*,
  *but*, *usually*); no rare idioms or slang.
- **`B1–C2`:** everyday colloquial chunks, discourse markers, natural word
  order, and the target language's reflexive/phrasal constructions. Higher levels
  add fluent reasons, conditions, clarification, pushback, and nuanced reactions
  rather than rarer or more literary vocabulary.

Keep practice sentences within the target level's per-line cap. `A0` and `A1`
keep their staged caps below. At `A2–C2`, use the typology caps in the ladder:
aim for most lines around three quarters of the cap and rewrite any line more
than `30%` over.

At every level, follow the selected language's recorded variety and keep one
speech level and one form of address per speaker through the lesson (never
switch between informal and formal "you" for the same speaker). Japanese uses
polite です/ます with strangers and staff, with plain form only between friends
or equals stated in the scene; Korean defaults to 해요체 unless the scene
establishes another style.
Short natural questions and reactions can be shorter. Split long explanations
at natural sentence boundaries. Prefer ordinary spoken words, finite spoken
clauses, and everyday conversational phrasing over literary participles,
poetic metaphors, scenery clichés, bureaucratic wording, purist dictionary
calques, or multi-clause essay sentences in every target language.

Every `text` field contains only spoken target-language content. Keep speaker
prefixes, stage directions, parenthetical notes, slashes, pronunciation guidance
and translations out of it. Naturally borrowed words are fine. Put idiomatic
base-language meanings in `translation`, and keep **1:1 translation alignment**:
every `translation` must match its own single `text` entry 1:1 (never merge two
target sentences into one translation or split one target clause across two
sentence entries).

Author dual titles on every new draft: `titleBase` (in the learner's base
language) and `titleTarget` (in the target language), alongside `title`. Respect
`lessonTitleLanguage` (`"auto" | "base" | "target"`) from context when choosing
the primary `title` display.

### Spoken register

Spoken register is an authoring conversation choice rather than a `draft.json`
property or `--register` CLI flag; match the situation naturally or honor an
explicit preference in phrasing and pronouns:

- **`auto` (default):** infer register from the speakers' relationship and setting.
- **`casual`:** relaxed everyday peer-to-peer speech, friendly contractions or
  particles, informal pronouns and greetings, and warm conversational fillers
  between friends, neighbors, or close colleagues.
- **`neutral`:** clear, natural everyday spoken language usable across daily
  interactions without overly slangy phrasing or stiff formality.
- **`formal`:** polite, respectful spoken register for officials, clients,
  doctors, or strangers (formal address pronouns and titles, courteous requests,
  and clear phrasing without stiff legalese).

### Interview, Island Radar, `vocabPace`, and reuse

When `context --island ID` is available during interview and drafting:

- **7-dimension Island Radar:** silently scan covered `lessons[]` (`title`,
  `description`, `beatGists`, `stage`, and `remedialListen`/`lowRetentionListen`/
  `relearning` flags) across (1) people and roles, (2) setting and micro-context,
  (3) core tasks and problems, (4) register and tone, (5) key frames and grammar,
  (6) frequent vocabulary to recombine (drawing on `coreVocabulary` and
  `studiedVocabulary` entries as well as `islandExtension.recombinationPool`),
  and (7) sequence or next realistic situation. Propose one concrete uncovered
  scene tied to `personalFacts` (which are shared account-wide across all target
  languages) and invite confirmation or a pivot.
- **First Studio interview target:** when planning a learner's initial pack (no
  prior lessons yet), aim for a `5`-lesson opening sequence when building an
  initial pack (at `A0`, Lesson 1 for a learner at zero is a first meeting; see
  the `A0` ladder entry), unless the
  learner explicitly asks for a single lesson.
- **Level-scoped interview depth:** at `A0–A1`, keep interview questions focused
  on concrete personal anchors (setting, who is there, one everyday action, or
  one yes/no contrast) so the scene stays tight. At `A2–C2`, explore one single
  scene in depth (who, snag or wrinkle, reaction and resolution), and preserve
  verbatim in lesson notes any real-life moment, snag, or exact phrase the
  learner got stuck saying so you can weave it into complication or trade-off
  beats.
- **`vocabPace` (`"tight" | "balanced" | "rich"` from `context`):** the default
  is `"tight"` when the pair crosses language families or the target adds a
  tonal system or non-European script the base language does not share. Pace
  changes only the new-item budget in the level entries below; it does not
  change sentence count, line caps, or how natural the scene should be.
- **Authoring precedence (strict order):**
  1. Natural spoken register ("Say It Tomorrow") and authentic learner facts.
  2. CEFR level control, `vocabPace`, per-line breathability, `1:1` translation
     alignment, island progression, and requested register.
  3. At `A0–A1`, the known-word budget governs recycling; there is no separate
     island or friction reuse target.
  4. At `A2–C2`, follow the reuse-pool rule in the ladder below. Skip anything
     forced; zero reuse always beats one unnatural sentence.

## Readings and word boundaries

Use the reading convention and spoken variety recorded for the selected
language. Mandarin uses pinyin automatically, with tone marks, ü, ordinary
word spacing and unmarked neutral tones: `我喜欢喝茶。` →
`Wǒ xǐhuan hē chá.` Do not ask the learner to approve the established standard.
For a meaningful first-language setup choice, explain what changes in practice,
recommend one option and ask one question at a time. For example, Arabic needs
a spoken variety and a consistent named learner-friendly convention; `ar` and
unvowelled script do not establish either. Reuse recorded choices on later
lessons. A display preference does not change the authored convention.

Write the target variety consistently: `pt` is European Portuguese and `pt-BR`
Brazilian Portuguese (never mix vocabulary, spelling or forms of address);
Arabic stays in the recorded variety with no dialect/Modern Standard mixing;
`cmn-TW` uses Traditional characters and Taiwan vocabulary; Cantonese (`yue`) is
colloquial Hong Kong Cantonese in Traditional characters (嘅, 咗, 唔, 係), never
Standard Written Chinese; `fr-CA` uses Québec everyday vocabulary.

Create readings with the rest of the lesson using your own language capability.
Every sentence, lookup word, expression and displayed constituent needs a
reading when the language is configured to use one. Choose the pronunciation
in the actual context, including ambiguous characters and inflected forms.
A card's reading belongs to its precise displayed original form; do not derive
it by slicing sentence pinyin or reading a different dictionary form. Keep
readings in their dedicated fields. Speech and alignment use only the original
target-language text, never readings or constituent explanations.

Use the CLI's stable token indices to author meaningful whole-word groups.
Mandarin character tokens are indexing units, not automatically words: group
`火车` as `huǒchē` / `train`, then explain its constituents `火` / `huǒ` / `fire`
and `车` / `chē` / `vehicle`. The whole-word meaning is primary; constituent
meanings explain its parts and need not add up to its contextual meaning.
Supply useful parts for other languages where appropriate; do not invent a
decomposition for every word or guess word boundaries from sentence readings.

Generate these fields during the existing draft and vocabulary stages, including
requested revisions. Regenerating original text also regenerates its associated
readings and breakdowns, bound to that exact text. A translation-only change
does not invalidate a sentence reading; it can still require updated vocabulary.
Use the existing preparation/validation flow for incomplete or stale output.
Do not add a separate pronunciation approval, manual review or direct editing
workflow. Validation checks source identity and completeness; it cannot prove
pronunciation accuracy. Readings alone do not establish speech-provider or
MMS-FA support for a language or variety.

## Unified `A0–C2` conversation ladder

Every new dialogue uses `method: "conversation"` across `A0–C2` between exactly
two speakers (`Standard` is the default at every level; `Short` is an opt-in
~12-line, `2–3` beat, max `2` short sentences/turn quick mode available at
`A1–C2`, not needed at `A0`). Legacy `"cups"` workspaces stay readable for
compatibility, while new lessons always use `"conversation"` or `"monologue"`.
Lessons above `A1` stay short enough to recall in one sitting; higher levels
grow through turn length and richer conversational moves, not more lines.

At `A2–C2`, follow the language's variety, address and level profile: use `2–3`
level-appropriate grammar or usage milestones where natural, keep later forms
out, use `3–5` natural target-language spoken markers, and avoid the language's known
spoken-form mistakes. Choose `1–2` conversational moves that fit the scene, not
the whole menu. `New items` means words plus lexical expressions, personal
words included.

Build the reuse pool from learner context in this order: `recentFriction`, then
the target island's `islandExtension.recombinationPool`, then still-shaky
`coreVocabulary` items with low `lessonCount`. Reuse at least `3` items at `A2`, `4`
at `B1`, or `5` at `B2–C2` where they fit, in fresh sentences rather than copied
lines. When planning a pack of `4` or more lessons at `A1–C2`, make the last
lesson a consolidation scene that recycles known material and adds at most `2`
new words or expressions unless the learner chooses otherwise.

`A2–C2` per-line caps by typology (`A2/B1/B2/C1/C2`):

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

- **`A0` (`absolute_beginner`, `unknown`), Core 100 Style Personal Micro-Dialogue:**
  Personalized `A0` lessons follow the app's Core 100 Words teaching lessons:
  tiny, warm, highly repetitive, and about the learner's own life.
  - `8–10` chunks (default `9`), `3` turn-aligned beats (`p1..p3`), `<= 6`
    words / `<= 8` Mandarin Hanzi / `<= 10` Japanese/Korean CJK chars per chunk,
    typically `3–5` words or `4–6` Hanzi.
  - **Turns:** the partner (`prompt`) speaks exactly `3` short lines, each a
    question or reaction built from words the learner knows; the learner
    (`response`) answers each with `1–2` short first-person lines (`3` at most).
  - **Known words:** build every line from `studiedVocabulary` in
    `/api/agent/context` (words from lessons with a listen or practice), plus
    words from lessons drafted earlier in the same pack. `coreVocabulary` also
    lists lessons the learner has not opened, so it is not a known-word list at
    `A0`.
  - **New-word budget:** at most `3` new words per lesson (aim for `2–3`). A new
    word is anything outside the known words, personal words included (a town,
    a pet, a job, a hobby). Personal words are welcome and make the lesson the
    learner's own, but each spends one of the `3` slots. Use every new word at
    least `3×` in different lines. Say a personal fact with the simplest
    everyday words ("I work at home on a computer", not a job title) and use at
    most `1` long place or person name, only when the lesson is about it.
  - Keep the whole lesson to about `10–15` different words, reusing the same
    few words line after line; never repeat a line word for word. Present tense
    only, `1` clause max, `1` affirmative/negative contrast, complete short
    replies (never a bare *"Yes."* or *"No."*); zero idioms, slang or fillers.
  - **Very first lesson** (`studiedVocabulary` empty and no earlier lesson in
    the pack): make it a first meeting like Core 100 lesson `1` (hello, the
    learner's name, how are you, a yes/no or *not* contrast, thank you) using
    only `5–7` starter words plus at most `1` personal word from the topic (for
    example *cat* in "I have a cat"); about `8–10` different words in total,
    each used `3×`, lines of `2–4` words. Leave the rest of the topic for later
    lessons.
  - **Early lessons** (the learner has met roughly fewer than `3` lessons): at
    most `1` of the `3` new words is personal; add further personal details one
    lesson at a time.
  - **Planning a pack:** one here-and-now, present-tense scene per lesson with
    `1–2` personal facts; turn past events and technical or abstract topics into
    simple present statements; order lessons so each reuses the earlier lessons'
    words.
- **`A1`, Anchored Short Exchange:** mirrors the app's A1 starter curriculum.
  - `10–13` chunks (default `12`, `3` beats `p1..p3`; `Short`: `8–10` def `10`,
    `2–3` beats), inside **1 single coherent scene** (no mid-lesson topic
    switches); turns mostly alternate (partner `1` line, learner `1`, sometimes
    `2`); complete reusable replies; zero idioms, slang, or fillers.
  - **Known words:** build most lines from `studiedVocabulary`; anything else is
    a new word, personal words included. Introduce `4–6` new words or
    expressions (`3–4` in `Short` or tight), each used at least twice and at
    least `2` of them `3×`.
  - **Stage** (sum the sentence counts of studied lessons, i.e. those with a
    listen or practice): under about `570` sentences is early, under about
    `900` mid, beyond that late.
    - Early: present tense, *want to* / *can* + verb, immediate plans; `1`
      clause per sentence.
    - Mid: adds the simple past for today or yesterday; at most `1` sentence
      joining `2` short clauses with *and*, *but* or *because*.
    - Late: adds near-future plans and simple comparisons; a few such joined
      sentences.
    - Line cap by stage (early / mid / late): Romance and Germanic `7/8/9`
      words, French, Hindi and Tagalog `7/9/10`, Slavic and Greek `6/7/8`,
      Korean, Turkish, Finnish, Hungarian and Arabic `5/6/7` words, Mandarin
      `9/11/14` Hanzi, Japanese `12/15/19` chars.
- **`A2`, Guided Everyday Conversation:**
  - `12–16` sentences (default `14`, `3–4` beats; `Short`: `10–13` def `12`,
    `2–3` beats). New items: `5–7` balanced, `4–6` tight, `6–8` rich; in
    `Short`: `4–6` balanced, `3–4` tight, `5–7` rich.
  - `1–2` sentences/turn (`max 2` in `Short`) inside a single scene. Routine
    exchanges: what happened, simple plans, reasons or preferences, accepting
    or declining, asking back. About a third of new items are chunks, and each
    new item appears at least twice. Build on `studiedVocabulary` where it
    exists.
- **`B1`, Connected Everyday Conversation:**
  - `14–18` sentences (default `16`, `4–5` beats; `Short`: `10–13` def `12`,
    `2–3` beats). New items: `6–9` balanced, `5–7` tight, `8–11` rich; in
    `Short`: `5–7` balanced, `4–5` tight, `6–8` rich.
  - `1–3` consecutive sentences/turn (`max 2` in `Short`); let the learner
    finish a connected idea before the partner speaks. Coping with a practical
    hiccup, telling a short past experience with background, and giving a brief
    opinion with a reason. About half of new items are chunks, and each new
    item appears at least twice.
- **`B2`, Natural Everyday Nuance:**
  - `16–20` sentences (default `18`, `4–5` beats; `Short`: `10–14` def `12`,
    `2–3` beats). New items: `7–10` balanced, `6–8` tight, `9–12` rich; in
    `Short`: `5–8` balanced, `4–6` tight, `6–9` rich.
  - `1–4` consecutive sentences/turn (`max 2` in `Short`). Taking and defending
    a position, hedging, negotiating, clearing up a misunderstanding, and
    weighing trade-offs. About two thirds of new items are chunks; use each
    chunk at least twice, while a single word may appear once.
- **`C1`, Colloquial Precision & Sparring Partner:**
  - `16–20` sentences (default `18`, `5` beats; `Short`: `10–14` def `12`,
    `2–3` beats). New items: `7–10` balanced, `6–8` tight, `9–12` rich; in
    `Short`: `5–8` balanced, `4–6` tight, `6–9` rich.
  - `1–4` consecutive sentences/turn (`max 2` in `Short`). Socially delicate
    situations, implying and softening, and telling an anecdote with timing;
    the partner has their own agenda and reads between the lines. Three
    quarters or more of new items are chunks, used once or twice.
- **`C2`, Colloquial Precision & Sparring Partner:**
  - `16–20` sentences (default `18`, `5` beats; `Short`: `10–14` def `12`,
    `2–3` beats). New items: `6–9` balanced, `6–8` tight, `9–12` rich; in
    `Short`: `5–8` balanced, `4–6` tight, `6–9` rich.
  - `1–4` consecutive sentences/turn (`max 2` in `Short`). Native pace, banter,
    irony or understatement, persuasion with something at stake, quoting
    people, and mid-sentence self-correction. Nearly all new items are chunks,
    used once or twice, with no more idioms than a real person would use.

### Turn-aligned beat structure (`A0–C2`)

Sentence count is separate from turn count; let the learner finish a connected
thought before the partner responds, while keeping each sentence inside the
level's per-line cap. At `A2`, use one clause or two joined by a simple
connector; at `B1–B2`, keep one main idea per sentence; at `C1–C2`, short
reactions and dropped words may sit beside fuller lines within the cap. Never
write verbatim back-to-back loops (`s[i].text !== s[i - 1].text`).

Organize every dialogue into contiguous turn-aligned beats (`3` at `A0` and
`A1`, `2–3` in `Short`, `3–4` at `A2`, `4–5` at `B1–B2`, `5` at `C1–C2`;
`<= 12` beats total) with matching `paragraphs: [{ id, gist }]` (`4–10` word concrete,
action-oriented learner-base-language summaries). Start each new beat ONLY at a
clean speaker-turn boundary: never split one uninterrupted same-speaker turn
across two paragraph IDs. Beats and gists power 3-pass Lag shadow (Shadow 1:
`Read along` -> `Key cues` -> `Pure ear`; Shadow 2: `Key cues` -> `Blind flow
1` -> `Blind flow 2`) and Keep beat recall, where `Blind flow` displays only the
beat `gist`. Vary openings and settings to fit the real scene instead of forcing
generic café small talk.

For new conversation drafts, use one sentence per `sentences` entry; developed
turns span consecutive entries by the same speaker. Retain an approved draft's
existing chunks, including short combined sentences.

## Level-aware monologue (`monologue`)

When `monologue` is explicitly requested (or preserved from a 1-speaker `keep`
source), write one cohesive first-person spoken talk as if speaking aloud to a
friend or acquaintance (like a voice note or casual chat, never a written memoir,
blog post, or essay), grounded strictly in recorded or supplied facts:

- **`A0–A1` (Snowball Monologue, `2–3` beats `p1..p3`):**
  - `A0`: `8–10` chunks (default `9`), `<= 6` words / `<= 8` Hanzi / `<= 10`
    Japanese chars; the same known-word and `3`-new-word budget as the `A0`
    conversation entry above (personal words count, each new word `3×`, about
    `10–15` different words, first-lesson and early-lesson rules); present tense
    only, `1` clause max, `1` affirmative/negative contrast pair; zero idioms.
  - `A1`: `10–13` chunks (default `12`; `Short` `8–10` def `10`); the same
    known-word budget, stage grammar and stage line caps as the `A1`
    conversation entry above; zero idioms.
  - Structure across `p1..p3`: `p1` simple personal anchor -> `p2` chained
    present-tense routine or preference -> `p3` affirmative/negative contrast or
    immediate detail. Include NO `p4` trade-offs and NO rhetorical question.
- **`A2–C2` (`3–5` natural beats `p1..p5`, or `2–3` beats in `Short` mode):**
  - `A2`: a voice note about a routine or a plan.
  - `B1`: what happened and why it mattered.
  - `B2`: a decision with its pros and cons.
  - `C1`: an anecdote with tension and an aside.
  - `C2`: a story that quotes people, with irony.
  - Vary opening and setting naturally to fit the actual topic without forcing
    generic café-table framing: `p1` direct casual opener setting the real scene
    -> `p2` concrete routine or background -> `p3` typical interaction, plan, or
    short example -> `p4` honest preferences, trade-offs, or conditional
    variation (optional if `3` beats fit cleanly at `A2`, natural at `B1–C2`) ->
    `p5` grounded practical wrap-up with zero poetic clichés.

## Casting and facts

Cast the learner and one local peer interlocutor suited to the situation (never
`"Teacher"` or `"Tutor"`), using known names accurately. Use only recorded or
supplied biography; for generic lessons use relatable details without a real
learner's private facts. Keep grammatical gender agreement consistent using
`speakers.learnerGrammarGender` (`"masculine"`, `"feminine"`, or `"neutral"`,
seeded from `context`'s `learner.grammarGender`) and `speakers.partnerGender`:

- When `learnerGrammarGender` is `"masculine"` or `"feminine"`, use matching
  agreement both in the learner's own speech and when the partner addresses the
  learner.
- When `learnerGrammarGender` is `"neutral"` (including when `learner.gender` is
  `"prefer_not_to_say"` without a specific masculine/feminine choice), use
  neutral phrasing where natural in the target language instead of forcing
  masculine or feminine agreement, both in the learner's first-person speech and
  when the partner addresses the learner.
- Match the partner's own speech and the learner's address of the partner to
  `partnerGender` (`"male"` masculine, `"female"` feminine).

Dialogue drafts require distinct non-empty `speakers.learner` and
`speakers.partner` names (`learner !== partner`), both speakers appearing in
`sentences`, and distinct `voices.primary` (learner) and `voices.secondary`
(partner). Every dialogue entry repeats its explicit speaker name and fixed
role: `speakers.learner` always has `turnRole: "response"`, including their
questions; `speakers.partner` always has `turnRole: "prompt"`, including their
reactions. Assign roles by speaker name rather than row parity. In
`conversation` (`A0–C2`, including a 2-speaker `keep` transcript), keep the same
name and role across every sentence in a multi-sentence turn. For a
`monologue` (`kind`/`method: "monologue"`, including a 1-speaker `keep`
transcript), use only `voices.primary` and omit `speaker` and `turnRole`. Voice
bindings remain consistent with those speakers; the CLI handles provider request
construction.

## Complete contextual vocabulary

Use the CLI's exact token indices and sentence hashes. For every token,
including function words, supply a concise in-context gloss or grammatical role
in the base language, `lemma`, `pos` and `form`. Glosses normally use 1–5 words;
give the meaning in this sentence instead of a dictionary list. Adapt analysis
to the target language: citation forms, intrinsic reflexivity/separability,
verb aspect where relevant, noun gender/class, and helpful script readings.
Explain the actual inflected or syntactic form and what governs it, such as
case after a preposition, person/tense, agreement or a clitic's role. For
purely grammatical tense/mood helpers (for instance Croatian `sam/si/je/smo/ste/su`,
`ću/ćeš`, `bih/bi`), write a helper gloss such as `"past helper (1st sg.)"` or
`"future helper (2nd sg.)"`, never a bare subject pronoun like `"I"` or `"they"`.

### Stable vocabulary identities

Author `countingForm` for every token and whole-word group alongside its
contextual analysis. It must be completely plain in the original target writing
system: the bare dictionary headword, not the displayed inflection, translation,
or transliteration. Use the same headword across lessons and inflections (for
example, Croatian `pijem` and `piješ` both use `piti`; Mandarin `喜欢` uses
`喜欢`, not `xǐhuan`). Retain an intrinsic reflexive particle when it is part of
the lexical headword. Keep gender, noun class, part-of-speech labels, aspect
partners, pronunciation, parentheses, `/` tags, and explanatory notes in
`lemma`, `pos`, `form` or `note`, never inside `countingForm` (because `P2`
recall hints read `countingForm` directly to reveal clean `[base-word]` cues).
Do not invent a compound headword to combine unrelated words.

Author all multi-character word groups correctly. `喜欢` is one whole word;
its constituent `喜` and `欢` still have their own readings, explanations and
counting forms for the lookup display, but are not additional word encounters
when the group is present. Separate single-character words remain separate.
Expressions also need `countingForm`: their plain original-script citation form
or construction pattern, separate from any argument or grammar annotations in
`canonical`. Use one `…` for a variable slot: `是…吗`, `和…一起`, or `i … i …`.
Keep fixed words and intrinsic particles; omit labels such as `(+ dat.)` or
`(impf.)` as well as `/` alternatives. Never supply a single-word non-CJK
`countingForm` with `"kind": "lexical"` (split periphrastic verb inflections
use `"kind": "grammar"`). Their existing readings remain bound to the exact
displayed `canonical`, not to the counting form. Expressions are counted
separately from words; shared indices must not inflate word totals.
Punctuation and standalone numeric tokens do not establish vocabulary items.

These identities support counts of distinct words heard and repeated word
exposures, not claims that a learner has mastered the vocabulary. A metadata-only
repair must preserve the original text, translations, sentence IDs, readings,
audio, alignment and existing practice history. Do not strip annotations with
a heuristic and call the result reviewed: resolve the actual headword from
the sentence and its contextual analysis. Flag genuine ambiguity for review.
Never reimport a lesson as a duplicate merely to update its vocabulary metadata.

Capture only true multi-word dictionary units and split periphrastic verb pairings in
`expressions`, never whole clauses or free modifiers:

- `"kind": "lexical"` (omitted defaults to `"lexical"`; counted in expression vocabulary):
  intrinsic reflexive/pronominal verbs (`dogoditi se`), verbs/adjectives with a
  fixed governed preposition **stopping at the preposition** (for `"A što se
  dogodilo sa starim tvornicama?"`, annotate `[2, 3, 4]` as `"dogoditi se s"`,
  never `"što se dogodilo s tvornicama"`), separable/phrasal/light-verb units,
  fixed connectors/correlatives (`na miru`, `和…一起`, `是…吗`), lexicalized
  compounds (`你好`), and true non-literal idioms/sayings. When a `"lexical"`
  unit appears in a compound tense (`Proizvodili su se`), include the auxiliary
  clitic (`su`) inside that single `"lexical"` entry instead of adding a
  duplicate `"grammar"` entry.
- `"kind": "grammar"` (highlighted for learners as a single unit with a
  `grammar` badge, but excluded from expression vocabulary so its helper and verb
  still count as separate words): split periphrastic verb inflections where an
  auxiliary/helper clitic carries tense or mood (`prešao sam` → `canonical: "prijeći"`,
  `countingForm: "prijeći"`; `ćeš popiti` → `popiti`) or discontinuous particles
  like `慢一点` (`countingForm: "…一点"`).
- **Explicit exclusions**: never create an expression for free subjects,
  objects, or modifiers; modal/aspect verb + infinitive (`može prepoznati`,
  `počele propadati`); copula `biti` + free adjective/noun (`biti živ`,
  `bila stroga`); ordinary preposition + noun (`sa starim tvornicama`,
  `u svakodnevnom životu`); literal verb + object (`喝茶`, `踢足球`); literal
  negation + verb (`不喜欢`); or multi-character CJK single words (`喜欢`, `足球`
  belong in `groups`, not `expressions`).

Include split or discontinuous parts using sorted, possibly nonadjacent indices.
Shared clitics, auxiliaries or prepositions and nested constructions can belong
to several entries; include the shared index in every entry it actually
participates in. Link each participating word through `exprIds`, retaining its
own token gloss and morphology. Add a literal explanation only for a
nontransparent expression, and a note only when it explains useful grammar,
register or scope.

Add progressive recall and shadow anchor hints
(`"hints": [{ "indices": [...] }, ...]`) with `1–2` disjoint, strictly
ascending 0-based token-index objects for every sentence with `>= 2` tokens
(`[]` for `<= 1` token; schema allows `0..2` entries; they power `Produce &
recall` reveals and the `Key cues` pass in 3-pass Lag shadow):

- `hints[0]` reveals the strongest retrieval cue first (an idiom, lexical unit,
  phrasal/reflexive frame, or central predicate).
- `hints[1]` (for sentences with `>= 4` tokens) reveals a separate secondary verb
  frame or content anchor disjoint from `hints[0]`.
- Each entry uses strictly `{ "indices": [...] }` (`0 <= i < tokens.length`),
  leaves at least one token unrevealed, keeps multi-character `groups` intact
  unless a single group covers the entire sentence, and avoids proper names
  already visible in the base-language translation when other content words
  exist.

Use [workspace files](workspace.md) for the saved schema and resumable merge
commands. Complete vocabulary is required even for an existing recording or a
faithfully preserved source.
