# Meeting Intelligence - Minutes and Action Items from Multilingual Calls (Case Study)

An on-prem pipeline that turns a recorded call into minutes: who must do what and by when, each
item linked to the moment it was said. Calls are in Kazakh, Russian and English, often mixed in
one sentence. Everything runs on open-weight models; no audio or text leaves the machine.

The deep-dive (sections 3-5) is action-item extraction: how I got from a prompted LLM that
invents and repeats items to a pipeline where code checks every item the model proposes.

> Built at a product company for its video-conferencing and document-workflow products. Code,
> prompts, recordings and infrastructure belong to the company and are not published here. This
> document has the problem, the decisions with their trade-offs, the evaluation method and
> aggregate numbers only.

**Status: prototype.** All quality numbers below come from two scripted test calls and public
recordings, not from live customer meetings. Section 6 says what that does and does not prove.

## 1. Problem

After a meeting someone has to write down the tasks: text, assignee, deadline. People skip it or
do it late. The system drafts that list and a human confirms it before any task is created.

The hard part is **trust**. One invented deadline or one task assigned to the wrong person and
the draft is no longer used. So every item must be traceable to a quote in the transcript, and
anything the system is unsure about goes to a separate "not included" section with a reason,
instead of being dropped silently or shown as a task.

## System overview

```
per-participant audio tracks
   │
   ├─► voice activity detection ─► speech recognition (kk / ru / en, code-switching)
   │                                        │
   │                          LLM post-correction with a meeting glossary
   │                                        ▼
   └──────────────────────────────► transcript  [HH:MM:SS] Speaker: text
                                            │
   4-minute chunks ─► extract items (text, assignee, due, quote, time)
        ─► merge ─► second pass over uncovered turns
        ─► verify (LLM verdict per item) ─► code checks ─► ordered rule lists
        ─► minutes: "Tasks" + "Not included, with reason"
        ─► translation ru / kk / en, checked by code
```

| Stage | What it does | Key decision (and its price) |
|---|---|---|
| **Speech recognition** | Audio tracks to text with timestamps | One multilingual model replaced a three-model setup (base model + language router + Whisper for English): same or better WER, 3-4x faster. Price: weaker on Russian with English terms. |
| **Post-correction** | Fixes terms and names using a glossary | A 12B LLM. A 4B model was twice as fast but **added words nobody said**, so it was rejected. |
| **Extraction** | Items with a quote and a timestamp | The model must cite. An item whose quote is not in the transcript is not a task. |
| **Second pass** | Re-reads only turns that look like a request or a promise and produced no item | Code picks the candidates, the model decides. Recovered items that sit between two others in one long turn. |
| **Verification** | LLM verdict per item: keep, drop, fix | The verdict is advice. Code decides what happens with it (section 4). |
| **Selection rules** | Duplicates, done-during-the-call, chair-only meetings, assignee by address | Each rule is one function; order is an explicit list. |
| **Translation** | Minutes in another language | Code checks numbers, times, months, weekdays and fixed terms. One retry with a hint, then the original is kept and marked. |

## 2. Constraints

| Constraint | Consequence |
|---|---|
| Meetings are confidential | Open-weight models, self-hosted, no cloud APIs |
| Development hardware: one laptop, 16 GB, no discrete GPU | One 12B model in memory, one request at a time |
| Three languages, mixed in one sentence | No language-specific pipeline branches; checks must work for all three |
| A human confirms the draft | Precision matters more than recall; unsure items are shown separately, not hidden |

Time on the laptop for a 23-minute call: recognition about 40 s, post-correction 2.5-10 min,
minutes about 15 min (about 18 model calls).

## 3. Evaluation first

- **Gold set:** tasks written from the call script before any run. A task counts as found only
  with the right meaning; assignee and deadline are scored separately.
- **Duplicates are false positives.** Two items for one task cost precision.
- **The LLM judge is not ground truth.** Matching protocol items to gold items by an LLM was
  kept for quick checks; reported numbers use a manual match table that a script scores.
- **Determinism is verified, not assumed.** Temperature 0, fixed seed. Two runs of the same code
  on the same call gave 18 of 18 identical request-response pairs. A difference between runs
  therefore means the code or the input changed, not "model noise".
- **Record and replay.** Every model answer is stored under a hash of its prompt. Any refactor is
  replayed without the model and must produce byte-identical minutes.

## 4. What I tried, and why I kept or dropped it

### Speech recognition (scripted calls, WER)

| Variant | 18-min call | 45-min call |
|---|---|---|
| Whisper large-v3-turbo alone | - | 51.1% |
| Base model v1 alone (English written in Cyrillic) | - | 33.6% |
| v1 + language router + Whisper for English + LLM correction | 12.9% | 22.2% |
| Multilingual v2, no LLM correction | - | 23.0% |
| **Multilingual v2 + LLM correction** | **12.7%** | **21.7%** |

How to read these numbers:

- Both columns use one mixed recording with automatic speaker separation. With per-participant
  tracks, the layout the product uses, the 18-minute call gives 14.9% (character error rate 8.6%).
  Tracks cost about 2 points of WER and remove speaker-attribution errors.
- The 45-minute call is harder and its score is inflated: speakers often left the script and
  spoke in their own words, which counts as errors for every system alike. By language: Kazakh
  25.7%, Russian 17.1%, English 11.6%. Character error rate 15.4%.
- Two participants sat side by side without headphones. One voice leaking into the other
  microphone gave 28.3% WER on tracks; suppressing the neighbour's voice brought it to 14.9%.

Dropped along the way:

| Idea | Measured | Verdict |
|---|---|---|
| A larger speech LLM, 4-bit | 9 min per 20 min of audio, 15.3 GB peak, one segment lost | does not fit next to anything else |
| A fast kk/ru conformer | 4x faster on CPU, but a systematic letter-to-phrase defect and Kazakh output on Russian speech | rejected |
| Kazakh-tuned 9B LLM for summaries | invented a participant with five tasks | rejected |
| Streaming recognition for subtitles | +2.9 points WER at 640 ms look-ahead, real time | kept as an option |

### Action items

| Step | Scripted call A (17 gold tasks) | Finding |
|---|---|---|
| Prompted extraction + LLM judge | P 82%, R 82% | repeats and status reports listed as tasks |
| + item classification | P 88%, R 82% | reports and service talk separated |
| + second pass over uncovered turns | P 93%, R 93% | missed promises recovered |
| + rule lists, code-confirmed verdicts | **16 of 17, 1 false positive** | the remaining error is a repeat with a different deadline |

Scripted call B (12 gold tasks): 12 of 12, no false positives, assignee 12/12, deadline 11/11.
The rules were tuned on these same two calls, so these numbers are an upper bound.

A public 69-minute government session, mostly Kazakh, with an early version of the code: 14 of 15
instructions found, but strict precision only 39%. That gap is what the later rules were built for.

**Main finding:** the model is good at proposing and bad at deciding. Asking it to be stricter
moved errors between precision and recall. What worked was narrowing its job (propose an item
with a quote, give a verdict with a reason) and letting code accept or reject each claim:

- a quote must be found in the turn at that timestamp or a neighbour, by word order;
- every number in an item must be said in the surrounding turns, as digits or as words;
- a relative deadline ("by Thursday") is resolved to a date by code, never by the model;
- a "drop as duplicate" verdict is applied only if code confirms the overlap;
- a "fix" that introduces a number or a name not present in the fragment is rejected.

Other decisions, each settled by a measurement:

| Question | Measured | Decision |
|---|---|---|
| Give each chunk 2 or 4 neighbouring turns as context? | no gain over no context on both calls | no context; smaller prompts |
| Separate "decisions" list in the minutes? | no reliable way to score it; users need tasks | two sections only: tasks and not included |
| Add a rule for one specific miss on a scripted call? | - | no: rules wait for real recordings |

## 5. Engineering practice

How the pipeline is kept changeable:

- **One module per stage;** no file over 500 lines, enforced by a commit check.
- **Rules as data:** two ordered lists of small functions with one signature. Adding a rule does
  not touch the others, and the order is tested.
- **Golden runs in the commit hook:** two recorded calls are replayed on every commit; any byte
  of difference in the minutes blocks the commit until it is explained in the spec.
- **Spec before code:** each change starts as a short spec with acceptance criteria; a spec that
  grows past its scope is closed and the rest moves to a new one.
- **Refactor proof:** a change that should not alter behaviour is merged only when the replayed
  output is byte-identical.

## 6. Limits

- **No live meetings yet.** Scripted calls have clear speech, named assignees and no real
  interruptions. Real recordings with a gold set are the next step and the main risk.
- **Rules were tuned on the evaluation calls.** The public session number (39% precision, early
  code) is the more honest picture of an unseen meeting.
- **An engineering review found three high-severity defects**, none visible on
  the scripted calls: participant names matched by a four-letter prefix (two people with similar
  names become one), a number before a word that starts like a month name crashes the run, and
  malformed model output crashes the run instead of being skipped.
- **Single user, sequential.** Concurrency and latency on a GPU server are not measured.
- **One recording layout.** Several people on one microphone are not separated.

## Stack

Python · GigaAM-Multilingual v2 · Silero VAD · pyannote · Gemma 12B (llama.cpp / LM Studio,
OpenAI-compatible API) · ruff · pre-commit · make
