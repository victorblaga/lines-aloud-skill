# Spoken lesson authoring

Use these rules for new drafts, requested adaptations and contextual vocabulary
going forward; leave recorded existing content (such as existing Croatian
lessons) untouched unless a revision is requested. An approved draft stays
approved; continue its unfinished preparation and delivery without silently
rewriting it. When faithful preservation (`keep`) is requested on a supplied
source transcript, preserve the supplied wording and auto-detect whether the
source is a 1-speaker monologue (`kind: "monologue"`, `method: "monologue"`,
primary voice only, no `speaker`/`turnRole`) or a 2-speaker dialogue
(`kind: "dialogue"`, `method: "conversation"` when at least two lines carry
speaker labels like `Name: ...` from two distinct speakers, ignoring timestamps
or URLs; strip speaker prefixes from `text` and assign explicit `speaker` and
`turnRole` per sentence).

## Everyday register

Every sentence must pass the “Say It Tomorrow” test: a native speaker would say
it in the practical situation, and the learner could reuse it tomorrow, perhaps
by swapping one word. Use everyday vocabulary, idiomatic chunks, conversational
particles, natural word order and the target language's reflexive/phrasal
constructions. Higher levels add fluent reasons, conditions, clarification and
reactions; they do not call for rarer or more literary vocabulary.

Keep practice chunks breathable within the target level's per-chunk cap (`<= 6`
words / `<= 10` CJK characters at `A0`, scaling up to `<= 15` words / `<= 26`
CJK characters at `C1–C2`). Short natural questions and reactions can be
shorter. Split long explanations at natural sentence boundaries. Exclude poetic
metaphors, scenery clichés, bureaucratic phrasing, purist dictionary calques and
multi-clause essay sentences. For example, in Croatian, use everyday words such
as `laptop`, `mobitel`, `auto` and `dućan`, natural chunks such as `na miru`,
`izvan sezone`, `zar ne` and `dogovoriti se`, and finite clauses instead of
written participles ending in `-ući` or `-avši`. Apply the equivalent
spoken-register distinction in every target language.

Every `text` field contains only spoken target-language content. Keep speaker
prefixes, stage directions, parenthetical notes, slashes, pronunciation guidance
and translations out of it. Naturally borrowed words are fine. Put idiomatic
base-language meanings in `translation`, and keep **1:1 translation alignment**:
every `translation` must match its own single `text` entry 1:1 (never merge two
target sentences into one translation or split one target clause across two
sentence entries).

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

### Island radar, recombination (`P5`), and light friction salting (`P7`)

When `context --island ID` is available during interview and drafting:

- **7-dimension Island Radar:** silently scan covered `lessons[]` (`title`,
  `description`, `beatGists`, `stage`, and `remedialListen`/`lowRetentionListen`/
  `relearning` flags) across (1) people and roles, (2) setting and micro-context,
  (3) core tasks and problems, (4) register and tone, (5) key frames and grammar,
  (6) frequent vocabulary to recombine, and (7) sequence or next realistic
  situation. Propose one concrete uncovered scene tied to `personalFacts` and
  invite confirmation or a pivot; explore that one scene in depth (who, snag or
  wrinkle, resolution). Whenever the learner brings up a real-life moment, snag,
  or exact phrase they got stuck saying in their topic or interview replies,
  preserve their reported wording verbatim in lesson notes and weave it naturally
  into the scene's complication or trade-off beats.
- **Authoring precedence (strict order):**
  1. Natural spoken register ("Say It Tomorrow") and authentic learner facts.
  2. CEFR level control, per-chunk breathability, `1:1` translation alignment,
     island progression, and requested register.
  3. **`P5` island recombination:** when `islandExtension.recombinationPool` is
     present, weave `4–6` familiar items naturally across the lesson where they
     fit the scene (up to `6–8` in longer `B2–C2` BYO-AI scenes when natural),
     using fresh sentence slots and shifted grammatical frames (tense/aspect,
     negation, question, or conditional) without copying earlier lines verbatim;
     never force awkward reuse.
  4. **`P7` light friction salting:** when `recentFriction` items are present,
     lightly salt at most `1–2` targets per lesson into natural new
     contexts (at most roughly 1 weave per 6 sentences, `<= 1–2` weaves max).
     **Mandatory skip-if-forced rule:** zero weaves always beats one unnatural
     sentence.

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

## 1-2-3 Cups (`A0–A1`)

For `A0` (`absolute_beginner`, `unknown`) and `A1` dialogues, `method: "cups"`
(high-repetition pattern dialogue) is mandatory unless an explicit format or
faithful-preservation (`keep`) request applies. Use `Short` as the default
length for `A0–A1` and `Standard` when a fuller lesson is requested:

- `A0` (`absolute_beginner`, `unknown`):
  - `Short` (default): `10–12` chunks (`12`, `2` rounds × `6`), `3–5` new words.
  - `Standard`: `16–20` chunks (`18`, `3` rounds × `6`), `4–6` new words.
  - Per-chunk cap: `<= 6` words / `<= 10` CJK chars per chunk.
- `A1`:
  - `Short` (default): `10–12` chunks (`12`, `2` rounds × `6`), `4–6` new words.
  - `Standard`: `18–22` chunks (`20`, `3` rounds), `6–8` new words.
  - Per-chunk cap: `<= 8` words / `<= 13` CJK chars per chunk.

Build each round as a connected 6-Cup chain (`round` is an integer `>= 1`: `2`
rounds in `Short` `A0–A1`, `3` rounds in `Standard` `A0–A1`), tagging each
sentence's `cup` (and optional `patternId`) with explicit turn ownership:

1. `statement` (Cup 1 · Statement, partner odd turn `1`): partner models a
   concrete everyday line or core pattern.
2. `variation` (Cup 1 · Variation, learner even turn `2`): learner transforms
   the frame (person, location, time, object, or polarity swap).
3. `yes_no_question` (Cup 2 · Yes/No Q, partner odd turn `3`): partner asks a
   natural yes/no question testing the frame.
4. `response` (Cup 2 · Response, learner even turn `4`): learner answers directly
   in a complete sentence and carries the frame forward.
5. `open_question` (Cup 3 · Open Q, partner odd turn `5`): partner asks an open
   question (`who`/`what`/`where`/`when`/`which`/`how`).
6. `bridge` (Cup 3 · Bridge, learner even turn `6`): learner answers in a
   complete sentence and naturally bridges into the next detail or round.

Use optional `negative_contrast` (negation/contrast of the active frame) or
`extension` (a short natural follow-up) when a round includes an extra beat
(such as a `20`-chunk `Standard` `A1` lesson), while keeping strict `1:1`
partner `prompt` / learner `response` alternation throughout the lesson.

Group each round under contiguous paragraph IDs (`"r1"`, `"r2"`, ...) and
populate `paragraphs: [{ id: "r1", gist: "..." }, ...]` with a brief `4–10`
word base-language summary of what each round covers.

Follow these non-negotiable Cups rules:

- **Beginner Repetition Rule (`4–6×` repetition + complete reusable
  sentences)**: At `A0–A1`, prioritize heavy repetition (`4–6×` per core word and
  pattern frame across genuine structural transformations: person swap, yes/no
  question, negation/contrast, open question, bridge) and **complete reusable
  sentences on every turn**: never write bare one-word or elliptical replies
  like *"Yes"*, *"No"*, or *"Me too"*, even if the Q&A exchange is slightly
  more structured and deliberate than casual native small talk. Keep everyday
  vocabulary and authentic grammar (including natural pro-drop omission of
  subject pronouns except when marking contrast). Never write back-to-back
  verbatim monologue loops (`s[i].text !== s[i - 1].text`).
- **Strict `1:1` speaker alternation**: adjacent sentences must alternate
  speakers (`s[i].speaker !== s[i - 1].speaker`) and roles (`prompt` on odd
  turns `1, 3, 5...`, `response` on even turns `2, 4, 6...`), with `1` sentence
  per turn.
- **Named local peer partner**: cast a realistic named peer suited to the
  setting (friend, neighbor, barista, coworker), never `"Teacher"` or `"Tutor"`.
- **Strict per-sentence caps**: every sentence must obey the level's word and
  CJK character limit (`1` clause max).
- **Spiral review every 5th lesson**: Lessons 5, 10, 15, 20, ... are spiral
  review 1-2-3 Cups lessons (`0` new words, or at most `1–2` glue words) that
  recombine earlier lessons naturally.

## One cohesive conversation (`A2–C2`)

For a new `A2–C2` dialogue, use `method: "conversation"` to write one
continuous, realistic interaction in the recorded setting between exactly two
speakers (`Standard` is the default length for `A2+`; `Short` is optional):

### Guided Everyday Conversation (`A2`)

`A2` replaces mechanical 6-Cup drills with natural, believable everyday
exchanges using simple constructs:

- `A2`:
  - `Standard` (default): `20–24` chunks (`24`), `8–10` new words.
  - `Short`: `10–14` chunks (`12`), `4–6` new words.
  - Per-chunk cap & turns: `<= 10` words / `<= 16` CJK chars per chunk; `1–2`
    short sentences per turn (no strict `1:1` alternation required).
- **Simple constructs & steady echo**: stick to simple everyday tenses, single
  clauses, basic connectors (*because*, *when*, *but*, *usually*), and no heavy
  slang or rare idioms. Keep exchanges believable and practical, and echo new
  words `3–4×` naturally across the conversation.

### Discourse escalation across `B1`, `B2`, and `C1–C2`

Sentence count is separate from turn count; do not force an even number of
turns. Give the learner room to finish an idea before the partner speaks,
varying turn length within the level's turn cap (`1–3` consecutive sentences at
`B1`, `1–4` at `B2–C2`) when an answer develops a reason, concrete example, or
distinction. Stop when the idea is complete; a 1-sentence turn is fine too. Keep
each individual sentence breathable (`1` main clause plus at most `1` short
subordinate clause within the level's word/CJK cap) and echo key expressions or
words `2–3×` naturally. The learner carries roughly two-thirds to three-quarters
of the substantive speech when the situation fits; the partner reacts and
follows up naturally instead of asking an interview question after every single
sentence. Learner questions and clarifications are welcome.

- **`B1` (Connected Everyday Conversation):**
  - `Standard` (default) `20–25` chunks (`22`), `8–12` new words/collocations;
    `Short` `10–14` chunks (`12`), `5–7` new words/collocations; `<= 11` words /
    `<= 18` CJK chars per chunk; `1–3` consecutive sentences per turn.
  - Combine clear everyday narration, past anecdotes, practical requests, and
    straightforward plans using common spoken connectors (cause, time sequence,
    simple contrast, real conditions) without multi-clause academic syntax. Let
    the learner explain what happened, why it mattered, and what they need next
    using concrete high-frequency chunks echoed `2–3×`.
  - Beats `p1..p5`: `p1` natural opener and greeting into the immediate
    situation -> `p2` concrete background update, routine, or problem -> `p3`
    practical back-and-forth with follow-ups, examples, and clarification ->
    `p4` comparing two options or explaining a straightforward reason or
    preference -> `p5` agreeing on next steps or closing naturally.
- **`B2` (Natural Everyday Nuance & Perspective):**
  - `Standard` (default) `22–26` chunks (`25`), `10–14` new
    words/collocations; `Short` `10–15` chunks (`12`), `5–8` new
    words/collocations; `<= 12` words / `<= 22` CJK chars per chunk; `1–4`
    consecutive sentences per turn.
  - Use confident conversational maneuvering: polite disagreement or pushback,
    colloquial hedging (target-language equivalents of *"actually"*,
    *"honestly"*, *"it depends"*), real-time repairs and rephrasing, weighing
    pros and cons, and hypothetical or conditional plans in relaxed speech. Let
    the learner hold extended `2–4` sentence answers when explaining stance or
    trade-offs while echoing idiomatic spoken chunks `2–3×`.
  - Beats `p1..p5`: `p1` natural greeting and organic pivot into the topic or
    catch-up -> `p2` exchanging concrete updates, context, or framing what
    actually happened -> `p3` substantive back-and-forth (probing details,
    clarifying a misunderstanding, explaining how something works plainly) ->
    `p4` exploring a real-life complication, condition, polite pushback, or
    trade-off with idiomatic reactions -> `p5` reaching a concrete mutual plan,
    takeaway, or warm natural sign-off.
- **`C1–C2` (Fluent Colloquial & Idiomatic Flow):**
  - `C1`: `Standard` (default) `28–34` chunks (`30`), `12–16` new
    words/collocations; `Short` `10–15` chunks (`12`), `5–8` new
    words/collocations; `<= 15` words / `<= 26` CJK chars per chunk; `1–4`
    consecutive sentences per turn.
  - `C2`: `Standard` (default) `28–34` chunks (`32`), `12–16` new
    words/collocations; `Short` `10–15` chunks (`12`), `5–8` new
    words/collocations; `<= 15` words / `<= 26` CJK chars per chunk; `1–4`
    consecutive sentences per turn.
  - Sound naturally conversational and culturally grounded: natural spoken
    fillers, implicit topic shifts, pragmatic softeners, understated humor or
    irony where appropriate, and lively or opinionated partner reactions (never
    passive Q&A), mixing crisp turn-taking with reflective multi-sentence stories
    while keeping each individual sentence breathable (`<= 15` words / `<= 26` CJK
    chars). Avoid textbook transitions and stiff written phrasing; favor
    authentic colloquial collocations echoed `2–3×`.
  - Beats `p1..p5`: `p1` natural in-the-moment opening dropping straight into
    shared context -> `p2` richer situational framing or compact real-life story
    with natural pacing -> `p3` sharp back-and-forth (reading between the lines,
    refining a point, trading perspectives) -> `p4` handling a subtle snag,
    shifting stance smoothly, or weighing social and practical implications ->
    `p5` unforced resolution, shared joke or agreement, and natural colloquial
    closing.

### Turn-aligned beat structure (`A2–C2`)

Organize `A2–C2` dialogues into `4–5` turn-aligned contiguous conversational
beats (`p1`..`p5`) matching the level's progression above, and populate matching
`paragraphs: [{ id: "p1", gist: "..." }, ...]` (`<= 12` beats total, concise
`4–10` word learner-base-language summaries per beat). Start each new beat ONLY
at a clean speaker-turn boundary: never split one uninterrupted same-speaker turn
across two paragraph IDs. Lines Aloud groups each beat's continuous audio from
`paragraphs` for 3-pass Lag shadow (Shadow 1: `Read along` -> `Key cues` ->
`Pure ear`; Shadow 2: `Key cues` -> `Blind flow 1` -> `Blind flow 2`) and Keep
beat recall, where `Blind flow` hides target text and displays only the beat
`gist`. Keep gists concrete and action-oriented in the learner's base language,
and vary openings and arcs naturally to fit the real scene instead of forcing
generic café small talk.

For new conversation drafts, use one sentence per `sentences` entry for practice
and alignment. A developed answer spans consecutive entries by the same speaker.
Retain an approved draft's existing chunks, including short combined sentences.
Cups (`A0–A1`) uses its connected `1:1` pattern rounds (`r1..rN`); do not impose
conversation turn lengths on `method: "cups"`.

## Level-aware monologue (`monologue`)

When `monologue` is explicitly requested (or preserved from a 1-speaker `keep`
source), write one cohesive first-person spoken talk as if speaking aloud to a
friend or local acquaintance (like an audio voice note or casual face-to-face
chat, never a written memoir, blog post, or essay), strictly grounded in recorded
or supplied facts:

- **`A0` (`absolute_beginner`, `unknown`) / `A1`:** short, direct, single-clause
  spoken statements in present tense about immediate personal routine and
  preferences within the level's per-chunk cap.
- **`A2`:** simple connected sentences in present, common past, and near plans
  with basic spoken links.
- **`B1`:** routines, short anecdotes, and practical reasons explained smoothly in
  everyday voice with natural spoken transitions.
- **`B2`:** honest trade-offs, conditions, repairs, and idiomatic commentary as if
  talking candidly with a friend or acquaintance.
- **`C1–C2`:** natural native voice note with understated humor, natural
  self-corrections, colloquial framing, and unforced pacing.

Structure across `5` contiguous beats (`p1`..`p5`) with matching
`paragraphs: [{ id: "p1", gist: "..." }, ...]` summaries: `p1` direct casual
opener setting the scene -> `p2` what you actually do day-to-day using reusable
everyday verbs -> `p3` how a typical interaction, plan, or routine plays out
with people around you (including short things you actually say or ask) -> `p4`
honest preferences, trade-offs, or conditional variation (including natural
spoken negations and a conversational rhetorical question plus short answer) ->
`p5` grounded practical wrap-up in plain human words, zero poetic clichés.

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
`conversation` (`A2–C2` or a 2-speaker `keep` transcript), keep the same name
and role across a multi-sentence answer; in `cups` (`A0–A1`), enforce strict
`1:1` speaker alternation with `1` sentence per turn. For a `monologue`
(`kind`/`method: "monologue"`, including a 1-speaker `keep` transcript), use
only `voices.primary` and omit `speaker` and `turnRole`. Voice bindings remain
consistent with those speakers; the CLI handles provider request construction.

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
