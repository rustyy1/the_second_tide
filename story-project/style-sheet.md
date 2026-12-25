---
type: style-sheet
dialect: british
preferred:
  - use: grey
    avoid: gray
  - use: harbour
    avoid: harbor
  - use: mould
    avoid: mold
  - use: monsoon
    avoid: rainy season
  - use: verandah
    avoid: porch
watch-words:
  - haunted
  - monster
  - supernatural
  - paranormal
  - demon
  - ghost
  - trauma
  - suddenly
  - jumpscare
  - mystery
allow-words:
  - seemed
  - heard
  - felt
  - remembered
---

# Style Sheet

House style Decisions for **The Second Tide** (Version 2.0 Locked Bible & Playable Script).

## Voice

First-person interiority is terse, physical, and grounded in damp Konkan texture: salt-swollen wood, wet *chira* laterite, tin-roofed static, cool brass, iron valve handles. Aarav notices how things work and where water collects before he names a feeling. Prose never diagnoses emotions from outside or announces that a moment is frightening.

> "The kitchen tap is shut tight, yet water keeps moving inside the sink trough—slow, measured, like steel set gently against steel."
> "A pale chalk mark stops at Shaila-mavshi's shin. Above it, the lime plaster dries darker every July."
> "Nobody locked the door. I only remembered the sound of iron meeting iron."

## Spelling And Usage

- Indian/British English conventions for prose and UI (`grey`, `harbour`, `mould`, `verandah`, `colour`, `catalogue`, `kerosene`, `torch` for flashlight).
- `preferred` enforces consistency across UI, subtitles, and scripts.
- Note: Marathi/Konkani words appear in *italics* on first use in narrative prose (romanised without diacritics for clean subtitle readability) and regular type inside dialogue when natural to the speaker.

## Capitalisation

- **The Backwash** — capitalised only in design notes and Vilas's late journal margin as a working label; villagers never use the English phrase (they say *saad*, *parat-paani*, or *bharati*).
- **Kharland**, **Guru Purnima**, **Ashadha Purnima**, **Zilla Parishad (ZP)**, **Matsya-Sahakari**.
- Kinship suffixes hyphenated in English prose: *Shaila-mavshi*, *Vilas-kaka*.

## Hyphenation And Compounds

- `chira-kaularu`, `low-tide`, `high-tide`, `screw-spindle`, `print-through`, `slap-echo`, `ice-plant` (adjective), `ice plant` (noun), `microcassette`.

## Numbers, Dates, And Time

- In-world timestamps use 24-hour format in logs, tide tables, and scene cards (`05:30`, `19:28`, `22:10`).
- Dates use `20 July 2024` in prose and `YYYY-MM-DD` in YAML frontmatter.
- Elevations in metres relative to Mean Sea Level (`+0.6 m MSL`).

## Dialogue And Punctuation

- Straight double quotes in YAML; typographic quotes optional in export.
- Em-dash (`—`) for interrupted speech; ellipsis (`…`) strictly for trailing uncertainty or cut-off tape playback.
- Max three spoken lines between a physical beat, silence, or environmental sound cue.
- Tape playback transcripts tagged `[TAPE-01 | 00:14]`, environmental cues tagged `[SFX]`, internal observations subtle and minimal.

## Character Voices

- **Aarav Sawant:** Clipped, concrete, technical habits (`seal`, `switch`, `check`, `gauge`, `load`). Deflects emotional questions into repair tasks. Never uses `haunted`, `ghost`, `trauma`, `paranormal`, `monster`.
- **Vilas Sawant:** Logbook precision (`ebb`, `turn`, `pin`, `backwash`, `level`, `hold`) fraying into fragments as sleep fails. Never calls it a curse or monster.
- **Mugdha Sawant (2006 notebook):** Five-to-six-year-old Marathi-inflected syntax, colour nouns, simple present tense, miscounted dates, concrete household nouns (`Aai`, `Dada`, `ghanta`, `paani`).
- **Mugdha Sawant (2024 call):** Restrained warmth, practical check-ins (`eat`, `roof`, `train`, `leave it`), gentle refusal to rewrite her own memory to match Aarav's.
- **Shaila Kulkarni:** Retired ZP schoolteacher cadence—calm, courteous, gently corrective, feeds visitors before answering (`sit`, `beta`, `listen`, `enough`, `that rain`). Never uses `supernatural` or `guilty`.
- **Lata Sawant (2006 cassette):** Domestic multitasking, affectionate firmness, zero ominous foreshadowing (`pinch`, `supper`, `towel`, `don't touch`).

## Watch List

- `haunted`, `monster`, `supernatural`, `paranormal`, `demon`, `ghost`: break epistemic ambiguity if used by Aarav, Vilas, or UI text.
- `trauma`: clinical therapy jargon violates Aarav's withdrawn voice and Shaila's village register.
- `suddenly`, `jumpscare`: signal cheap horror beats instead of earned dread.
- `mystery`: Aarav isn't solving a detective puzzle; he's looking for his father.
