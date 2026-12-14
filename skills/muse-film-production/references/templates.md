# Templates

Plain Markdown. One file per document. Dates absolute. Names in full at
first use. Open questions in their own section, each with the name of the
person who must answer it. Keep the shot log as a table in whatever tool
the user prefers; the columns are the discipline, not the software.

## Project document

```markdown
---
title: [Film title] — Project Document
date: [YYYY-MM-DD]
status: in production
---

# [Film title]

## Premise
[One paragraph. Premise only — never the ending in any outward description.]

## Choices locked for this production
| Choice | Decision | Date |
|---|---|---|
| Audience / format / spoken language | [who it is for / film, trailer or clip / language that audience follows] | |
| Style | [Paintbox Anime / named one-off look] | |
| Generators | [image generator] / [video generator] | |
| Music | [music-last / audio-first, no music] | |
| Versions | native landscape + native vertical, captioned finals | |

## Script lock
- Status: [draft / approved YYYY-MM-DD]
- Beat Book: [draft / approved with script YYYY-MM-DD; recreated after any script change]
- File: [exact path]
- Target runtime / timed total: [ ] / [ ]

## Canon ledger
| Item | Locked fact |
|---|---|
| Timeline / dates | |
| Cast size (total people in film) | |
| Object origins / prop inventory | |
| Character rules | |
| Theme-line budget (plant / echo / payoff) | |
| Ambiguity target (two readings held to the end) | |
| Protected silences | |
| Canon negatives (symbols, text, props that must never appear) | |

## Pacing budget
| Item | Budget |
|---|---|
| Shot lengths | most 2–7s; >8s needs internal beat every 2–4s |
| Inter-line gap | 0.3–0.4s, max 0.5s |
| Marked pauses | 2–3 × 0.9–1.5s; one climax pause ≤2.0s |
| Total dead air | ≤ ~12% of runtime |

## Voice bible
| Character | Register / rhythm / vocabulary / habits / forbidden phrasings |
|---|---|

## Style lock
- Style: [see references/paintbox-anime.md]
- Colour / black-and-white, per scene:
  | Scene | Choice | Reason |
  |---|---|---|

## Character lock
| Character | Exhaustive description (paste verbatim into every prompt) | Scale vs adult | Canon voice take |
|---|---|---|---|
| [Name] | [age band, build, face shape, hair, facial hair, skin tone, eyes/brow, expression register, wardrobe item by item] | | [file, ~5–8s line] |

## Reference bible index
| ID | Subject | View / state | Scenes served | Anchor file |
|---|---|---|---|---|

## Set lock
| Set | Master/cast plate | Floor-plan checklist (door wall, window wall, furniture count/orientation/occupant side, marks, prop homes) |
|---|---|---|

## Surface lock
| Set | Surface | Flat colour | Texture |
|---|---|---|---|

## Canonical colour record
| Location | Plate Lab mean/std | Named surface samples (region → locked value) |
|---|---|---|

## Sound cue sheet
| Cue | Type | Intended moment | Dramatic reason | Placement | Level rel dialogue |
|---|---|---|---|---|---|

## Open questions
| # | Question | Must be answered by |
|---|---|---|
```

## Shot log

One row per shot. A delivered cut carries these receipts.

| Shot | Scene | Census (shown / names) | Still approved | Transcript exact + complete | Speech rate (wpm) | Pitch median (Hz) | Voiceprint / accent | Colour ΔL/Δa/Δb, surfaces ΔE00 | Motion | Identity verdicts | Layout checklist | Speaker articulation | Props / scale | Trim (head / tail) | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| S001 | | | | | | | | | | | | | | | pass / re-roll |

## Line audit (assembled film)

| Line | Window | Audio stem source | Visible mouths in window | Articulation verdict | Speech rate (wpm) | Caption verified |
|---|---|---|---|---|---|---|

## Delivery receipts

- Runtime / average shot length / longest information pause (measured):
- Five longest information pauses, timestamps, what fills them:
- Speech rate: median / maximum words per minute across lines (measured register passes at 110–165; above 185 fails):
- Sync gate: worst measured displacement (must be ≤80 ms):
- Colour: worst ΔL/Δa/Δb and surface ΔE00 across shots:
- Loudness: integrated LUFS / true peak:
- Captions: frame-per-caption verified, .srt saved:
- Continuity strip passed / full watch-and-listen done:
- Known weaknesses, named plainly:

## Credits checklist

Before delivery, confirm the credits card carries all of:

- [ ] Title
- [ ] Director
- [ ] Writer
- [ ] Cast / voice credits
- [ ] Music credit
- [ ] Any standing credit line for the assistant

If any answer is still open with the user, hold delivery and ask rather
than shipping an incomplete card.
