# Branch Map & Narrative State Variables

All branching occurs cleanly at the end of `chapter-08` (Chapter 7: *The Second Tide*, `hook: decision`), yielding three equal-weight endings (`chapter-09`, `chapter-10`, `chapter-11`) with **6 emotional micro-variants** modulated by hidden integer trackers (never surfaced as morality points).

## Hidden Trackers (`0–10`)

| Variable | Meaning | Base (Mandatory Path) | Max (All Optional) | Setters (Chapters) | Readers (Endings) |
|----------|---------|----------------------|--------------------|--------------------|-------------------|
| `Memory` | Physical & historical clues recovered *and inspected* | `5` | `10` | `chapter-01..08` | `chapter-09` (A vs A+), `chapter-11` (C vs C+) |
| `Attachment` | Replays of cassettes beyond first listen + delayed replies to Mugdha | `1` | `10` | `chapter-01..08` | `chapter-10` (B vs B+) |
| `Acceptance` | Non-accusatory dialogue with Shaila, stopping Ch. 6 deck, not turning back twice in Ch. 7 | `0` | `10` | `chapter-04, 06, 07, 08` | `chapter-09` (A+), `chapter-11` (C+) |

## Boolean Flags

| Flag | Setter | Reader | Purpose |
|------|--------|--------|---------|
| `has_kk07_recorder` | `chapter-01` | `chapter-02..11` | Unlocks tape playback UI |
| `has_red_thread_key` | `chapter-01` | `chapter-03, 09, 10, 11` | Opens jetty shelter + ending motif placement |
| `found_lata_tape` | `chapter-02` | `chapter-06, 08` | Unlocks extra Shaila reaction + Memory +1 |
| `cleared_trawler_herring` | `chapter-05` | `chapter-06` | Removes "sabotage" dialogue option in Ch. 5 |
| `has_mugdha_notebook` | `chapter-04` | `chapter-06, 09, 11` | Mandatory Ch. 3 payoff + Ending A/C prop |
| `has_kkwc03_diagram` | `chapter-05` | `chapter-07` | Marks Gate B route on journal schematic |
| `has_2006_pink_slip` | `chapter-06` | `chapter-08, 09` | Optional folded note beneath photo in Ending A+ |
| `stopped_loop_deck` | `chapter-07` | `chapter-08, 10` | Acceptance +2 (stopped) vs Attachment +2 (rewound) |
| `turned_back_final_saad` | `chapter-08` | `chapter-09..11` | Subtle audio mix variant (quiet vs lingering tail) |

## Rejoin & Reachability Check

- Linear spine: `chapter-01 → 02 → 03 → 04 → 05 → 06 → 07 → 08`. Zero unreachable chapters.
- No mid-game splits that could cause `state-differs-by-path`!
- Three terminal endings from `chapter-08`:
  - `chapter-09`: Ending A — *The Release* (`destroy_recordings`)
    - `A+` if `Memory >= 7 && Acceptance >= 5`
    - `A` otherwise
  - `chapter-10`: Ending B — *The Return* (`preserve_recordings`)
    - `B+` if `Attachment >= 5`
    - `B` otherwise
  - `chapter-11`: Ending C — *The Silence* (`leave_recordings_untouched`)
    - `C+` if `Memory >= 7 && Acceptance >= 5`
    - `C` otherwise
- Every mandatory clue, promise, and question resolves on ALL three paths (except `is-backwash-supernatural`, intentionally open).
