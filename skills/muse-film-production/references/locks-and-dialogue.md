# Locks and Dialogue — removing decisions from the generator

The generator is a joint audio-visual sampler, not a compositor. A plate, a
surface lock and prompt wording are suggestions it re-interprets on every
take: it re-exposes the room, re-invents the voice, and binds any spoken
line to the most prominent visible mouth. Style changes shrink these
errors; they cannot remove them. The locks below remove each decision from
the generator and own it by construction or in post.

## Set & census lock — hard gate

- **Master plate before anything.** One wide master plate per location,
  verified, with the floor plan written into the canon ledger: number and
  orientation of every major furniture piece, which wall holds door and
  window, each character's mark, where key props live. No shot generation
  before plate and plan exist. Shots are never generated from separate
  panels of a storyboard sheet whose panels already disagree.
- **Cast plate when established characters appear:** the set with those
  characters in locked positions, faces large and clear, verified
  side-by-side against the bible before any video generation. An empty set
  plate anchors only shots with no established character. If a plate
  carries a forbidden prop, edit the prop out while keeping the cast —
  never solve a prop problem by deleting the people.
- **Same plate on every call.** The identical master/cast plate is the
  first reference image on every generation call for that location.
  Additional references come after it, never instead of it. Animate *from*
  the plate: the prompt directs the generator to animate that exact image,
  so faces and geometry are inherited, not re-imagined from text.
- **Census lock.** The ledger states total cast size and the exact visible
  count per shot. Every prompt carries it verbatim, positively and
  negatively: "Exactly N people exist in this film. This shot shows
  exactly M: [names]. No other people, no extra furniture, no figures in
  the background." Furniture counts are stated the same way, and census
  negatives name the specific extra to exclude.
- **Audit per shot** on full-size start/middle/end frames: headcount equals
  census at every sampled moment; furniture count and orientation match
  the plan; each mark's occupant is the right person; key props match
  canon. Any mismatch kills the shot. Close-ups are not exempt — two
  characters must never appear to occupy the same mark in different shots.
- **Continuity strip before assembly:** one full-size frame per shot, in
  film order, compared across the whole film. Assembly is blocked until
  the strip passes. A room can be consistent inside each clip and still
  drift between clips.

## Identity & layout lock — hard gate

- **Face-identity audit per shot:** every established character's face
  against the bible portrait and, for a series, their verified frame from
  the previous episode — on face crops at equal scale. A face that reads
  as a different person kills the shot; "close enough" and wide-shot
  hiding are not passes. The audit log records a per-character, per-shot
  PASS/FAIL, for minor characters and animals too.
- **Layout checklist audit:** the floor plan as a checklist of fixed facts
  (door wall, window wall and height, each furniture piece's count,
  orientation, occupant side). Every shot checked against every item.
  "Looks like the same room" is not a pass.
- **Cross-episode check:** a returning character's first appearance is
  compared against their last verified appearance before the rest of the
  episode generates. A mismatch stops production at that shot.
- **Generic design, exhaustive description — never face-swap.** Do not
  anchor a character to a real person's likeness, and do not run face-swap
  standardisation; both were tried and make drift worse. Consistency comes
  from a generic, silhouette-distinctive design plus verbatim description
  discipline.
- **Five locks, pasted verbatim into every prompt:** (1) character identity
  sentence per character; (2) wardrobe and hero props; (3) one lighting
  sentence for the whole film, plus post colour ownership below; (4) voice
  description per character; (5) camera lock — locked-off for any shot with
  a face, moves only on faceless shots.
- **Re-attach the originals to every generation.** Never generate from a
  previous generation's unverified output; chaining forward drifts identity
  (and voice) a little more each hop. A failed clip is re-rendered from the
  original references with one variable changed for diagnosis. Two failures
  on one shot: reframe wider, then move the line off-camera, then named
  per-shot last resorts only with the user's approval.

## Deterministic colour lock — colour is owned by post

- **Canonical colour record at lock stage:** for every location, the
  approved plate's aggregate colour statistics (mean and standard
  deviation per channel in CIE Lab) plus named surface samples (wall,
  floor, key furniture, key wardrobe) with the exact sample regions. The
  Surface Lock table names colours; this record measures them.
- **Per-shot transfer, one constant transform per shot:** sample the shot
  (frames every 0.5s), compute aggregate Lab statistics, apply one constant
  Lab mean/std transfer toward the canonical record to every frame. Never
  per-frame auto-correction (it pumps), never an eyeball grade.
- **Measured tolerance gate:** after transfer, aggregate Lab means within
  ΔL ≤ 3.0 and Δa, Δb ≤ 2.0 of the canonical record, and each named surface
  within ΔE00 ≤ 4 of its locked value. Before/after numbers logged per
  shot. A shot the transfer cannot bring inside tolerance is rejected or
  reframed. Flashbacks and new locations match their own canonical plate.

## Speaker separation — binding is owned by construction

- **One line = one audio stem + one visible mouth.** The edit plan names,
  per line, its audio source and the one character whose mouth may
  articulate during its window.
- **One mouth in generation, not one person in the film.** Every dialogue
  performance is generated as a true single — only the speaker visible,
  dialogue the only sound. Listener, over-shoulder, two-shot and insert
  coverage is generated silently. In the edit, a line may begin on the
  speaker, cut mid-line to silent coverage while the voice continues
  (L-cut), return for its ending, and the next line may begin over the
  previous shot (J-cut). Hard limits: dialogue is never generated inside a
  multi-person take; during any part of a line window no non-speaker's
  mouth is visible at all (back-turned, turned away, out of frame, or
  genuinely occluded — visible-closed, distant or blurred fails); where
  the speaker appears in silent coverage, the speaker's own mouth is
  likewise not visible. Technical constraints are logged as constraints
  with countermeasures, never silently promoted to the film's aesthetic:
  no more than 3 consecutive single-speaker podium shots in the finished
  edit, and a monotony pilot — one full reel watched early for
  visual-repetition fatigue.
- **Off-camera lines are never generated inside a picture take.** The
  picture is generated as complete silence — no dialogue text, no described
  vocal performance anywhere in the prompt — native audio discarded, voice
  mixed in post as a separate stem. If a take mouths an off-camera line,
  the beat is rebuilt silent-plus-stem, not re-prompted and hoped over.
- **Dialogue-only generation — absolute.** The only sound in a dialogue
  take is the dialogue. No ambience, animal sounds, bells, knocks, effects
  or music described in or carried by the take: the generator binds any
  prominent sound to the visible mouth. Every non-dialogue sound is a
  separate stem added after picture lock; a discrete sound is placed in a
  silent, listener or cutaway shot, never over a speaking close-up.
- **No clipped lines:** every stem placed with clear head and tail room
  inside its window; the assembly audit verifies each waveform sits fully
  inside its window.
- **Assembled-film speaker audit:** every line window listed with line,
  audio source, visible mouths, articulation verdict (frames every
  0.2–0.4s). A correct transcript is not speaker evidence.

## Canon voice — casting and conversion

The generator re-invents voice, accent and pace per take; pitch-shifting
alone cannot fix timbre or accent. The proven route:

1. **Lock one canon voice per character** before production — a clean
   approved performance (~5–8s), or pre-recorded lines where the film's
   voices are recorded rather than generated.
2. **Generate natively, in multiple takes.** Picture and voice together,
   mouth formed against the words. The native clip audio is the performance
   audio. Prompt a speaking performance, close-up or medium close-up,
   locked camera.
3. **Cast by measurement:** transcript exactness (word-for-word, complete
   inside the window), articulation strip showing changing mouth shapes
   across the full line, pitch proximity to canon, voiceprint similarity
   against canon, and an accent/prosody listen. A take in the wrong accent
   is rejected before conversion however good its numbers — conversion
   converts timbre, not accent.
4. **Convert every non-canon take to the canon voice** with
   timing-preserving speech-to-speech conversion (Seed-VC is the proven
   tool; run it wherever the compute is). Timing, emotion and mouth
   movements survive; only speaker identity is re-rendered. The canon take
   itself is never converted. Transcript-gate source takes *before*
   converting — conversion faithfully preserves errors.
5. **Gates, measured before assembly:** voiceprint similarity in a healthy
   band (a good batch lands ~0.80–0.86 cosine; a weak line gets one re-run
   at higher diffusion steps, then is named to the user, not hidden);
   pitch medians clustered tightly around canon; converted transcript
   matching the source exactly; accent/prosody A/B listen per line at the
   delivery gate. Note: conversion output pitch may not follow source
   pitch — fix an out-of-band line with a post-conversion pitch shift by
   canon ÷ converted, then re-measure. A very short canon reference
   starves conversion; use a longer unit of the same locked voice.
6. **Garbled = redo, no asking.** Wrong or unintelligible words: re-run
   conversion, then re-cast the shot. Report after the fact.
7. **Dialogue hardening from the first take:** invented names embedded in
   a full sentence with phonetic respelling; explicit language lock
   ("speaks in English, exactly this sentence: …"); one beat per dialogue
   shot; no-text ban adjacent to the quoted line and to any described
   vocal performance, not only in the closing block.

Post-hoc lip-sync engines are not the dialogue route: measured, they
modulate a mimed performance instead of replacing it, and low-resolution
face ceilings warp on close-ups. A hosted lip-sync pass survives only as a
per-shot last resort for a named shot the native route demonstrably cannot
land, with the user's approval for that shot.

## Prompt lint — before any generation call

Plate first and identical; "faces exactly as in the first image, the same
people throughout"; census positive and negative; floor-plan facts
restated, "never swap sides"; prop negatives for the location; canon
negatives the production has locked (symbols, currency, flags, insignia,
readable text — whatever the project forbids, stated every time); language
lock on dialogue; dialogue-only sound; relative scale; opening composition
stated in the opening sentence (hour, sky contents, figure geometry,
full-bleed ground — a plate imports its own state as the opening frame);
continuing conditions stated as held states; exclusion over wording (frame
a forbidden surface out rather than describing its absence); every
reference normalised to target aspect. A prompt missing an item is not sent.

## Generator behaviour — build plans around it

- **No axis is banked.** Re-firing an identical prompt trades failure axes;
  gate every axis on every take. Once a prompt is right on every axis, a
  pure re-fire (zero variables changed) is a legitimate closer.
- **Probe before filing.** A take is a winner only with its probe line in
  hand (dimensions, frame count, duration). Verify every reference filename
  against the directory before firing.
- **Complete-silence prompting** for off-camera beats and wordless inserts,
  all speech references stripped. An empty transcript is speaker evidence.
- **Prompt wording cannot move performance timing** — the generator
  performs at its own pace regardless of stated numbers. Fix timing by
  construction: split lines at sentence boundaries over listening inserts,
  L-cut remainders, trim and tail-extend. Gate landmarks against placed
  audio.
- **Occlusion beats wording** for never-show locks: physical occlusion
  (face pressed into a pillow, curtain edge, window post) plus geometry
  plates whose face cannot read, leading the stack.
- **Register planning:** figures small in locked wides hold a painterly
  register most reliably; medium close-ups in colour can fall
  near-photoreal despite painterly plates. Plan singles accordingly, and
  state cool, diffuse light where register matters.
- **Shape locks:** size in frame beats adjectives. Gate props at their rest
  state, not in the hands; state a prop's singularity and starting
  location, and stage rest-state-sensitive props in hand or at rest from
  frame one.
