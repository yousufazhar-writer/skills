---
name: muse-film-production
description: Produce a complete short film with an AI assistant — image generation for stills and video generation for clips — from screenplay to verified final cut. Use when the user asks their agent to make, direct, animate, or edit a film, movie, short film, or video story, or asks how an AI-made film was produced. Covers locking audience, format and language, a Beat Book review before script lock, locking characters, sets, surfaces, colour and voices before animation, a reference bible, a stills approval gate, dialogue generated one speaker at a time with silent coverage at a measured natural speech rate, a measured verify gate for every clip, pacing and sync gates, captions, music-last mixing, and delivering native landscape and vertical versions.
license: CC-BY-4.0
metadata:
  author: Yousuf Azhar and Chotoo
  version: "2.1.0"
  source-film: "The Empty Handi (2026) — https://youtu.be/l-Cotiis8lQ"
---

# Muse Film Production

This process produced a 46-minute feature, *The Empty Handi* (540 finished
shots from 2,136 generated clips and 1,494 stills, 173 dialogue lines
verified word-for-word), and a run of short episodes since. It scales down:
start with one 2–3 minute scene, learn the whole pipeline, then build in
reels of 5–10 minutes approved one by one. Do not start with a feature.

The part that matters is not a clever prompt. A video generator holds
nothing between clips: it re-invents faces, rooms, voices, colour and
speaker binding on every take. Consistency is bought with locks written
before generation, references attached to every generation, and measurements
after it. Never pass a clip, a cut, or a claim on how it looks. Measure it,
log the measurement, and pass or re-roll on the numbers.

## Limitations, risks and benefits — read first

Full account in `references/limitations.md`. Before starting, make sure the
user understands the trade they are making:

- **Drift is the core trouble.** The generator remembers nothing between
  clips and re-invents faces, rooms, voices, colour, cast count and speaker
  binding every take. Locks and measurements reduce and catch drift; they
  do not eliminate it, and re-rolls are the normal case, not the exception.
- **That is why this process avoids hyper-realism and live action** and
  works in a flat anime style a generator can repeat recognisably. If the
  film needs photoreal people or a real person's likeness, say so plainly:
  this is the wrong process for it.
- **Dialogue is assembled, not performed together.** One mouth in frame at
  a time in generation, listeners filmed silently, lines carried across
  coverage in the edit, every take cast by measurement and converted to a
  canon voice. Overlapping or improvised conversation is effectively
  unavailable, and conversion fixes timbre, not accent.
- **Volume and measurement are the price.** The source feature took 2,136
  generated clips for 540 finished shots, a still for every shot, a
  reference bible at roughly 10x human-studio density, and per-clip plus
  assembled-film measurement (transcript, voice, speech rate in words
  per minute, face, room, census, colour, pacing, sync within 80 ms,
  captions). A correct transcript proves the words are there and nothing
  else — not the speaker, not the sync, and not that the line was spoken
  at a natural speed. Skipping measurement ships drift.
- **Post work is real work:** sound and music as separate stems timed
  against the locked cut, captions built in post (generated shots contain
  no text), and a native vertical version composed as its own production,
  not a crop.
- **The benefit:** a lone maker with an assistant can finish real films,
  failures are moved to where they are cheap (ledger, stills, canary), and
  consistency is repeatable by procedure across scenes and episodes —
  provided the film can live in a flat style and someone does the
  measuring. Start with one 2–3 minute scene so the user learns the true
  cost before committing to more.

## Defaults and choices

These are the defaults this process was proven with. The user may choose
otherwise; record the choice in the project document and hold it.

- **Audience, format, language:** lock who the film is for, what format
  it is (film, trailer, short clip), and which spoken language that
  audience actually follows, before building any version. For a language
  version, the dialogue itself is spoken in that audience's language and
  dialect, with matching subtitles as support; subtitles over dialogue
  the audience does not follow are not a substitute. Match the constraint
  level to the format: locks built for a long film must not turn a trailer
  into slow pans over stills, and a trailer is built as a trailer — hook,
  stakes, unresolved question, title — never a compressed film that
  resolves the arc.
- **Style:** a simple, repeatable flat-colour anime style (Paintbox Anime,
  `references/paintbox-anime.md`). Photorealism drifts shot to shot; a flat
  design can be repeated identically. A named one-off look for one
  production is fine — it does not change the default.
- **Generators:** one image generator for all stills, one video generator
  for all clips, chosen at the start. Do not silently substitute another
  generator as a fallback or rescue tool mid-production; a different
  generator is a different cast and a different room.
- **Music:** layered in last, after dialogue lock, always under dialogue
  (`references/sound-music-captions.md`). An audio-first film with no music
  at all is a legitimate named choice, not an accident.
- **Versions:** deliver native landscape and native vertical (1080×1920).
  Neither is a crop or a fitted copy of the other; compose and generate
  each orientation natively.
- **Captions:** every final version carries verified captions, burned in
  plus a matching .srt. Generated shots themselves must contain no text.

## The gates — ask the user only here

1. **Script and Beat Book** — full screenplay and its Beat Book (below)
   reviewed together and approved before any production. That approval
   locks the script.
2. **Locks and stills** — reference bible, master plates, and a still for
   every shot approved before any animation.
3. **Dialogue pilot / canary** — the hardest dialogue shot, and the first
   returning character's first appearance, approved before producing the rest.
4. **Final cut** — presented with its verify-gate receipts.

Between gates, do retakes, checks and re-rolls without asking about each
one. A shot that fails a gate is fixed and re-audited, never delivered
known-failed and never presented as done. Pause only for a hard external
limit or a choice that is genuinely the user's (story, canon, finalists).

## Step 1 — Lock the script against itself

- **Canon ledger.** Before drafting beyond the first block, lock timelines,
  dates, object origins, prop inventory, cast size, and character rules.
  Every later block is written against the ledger, never from memory.
- **Cross-block continuity audit** is a hard gate: read all blocks against
  the ledger, list every contradiction, and block production until zero
  remain or the user waives one by name. No unresolved assumptions or open
  questions may enter production.
- **Voice bible.** Every speaking character gets register, sentence rhythm,
  vocabulary sources, verbal habits, and forbidden phrasings, pasted
  verbatim into every drafting pass. Attribution test: strip speaker labels
  from a sample; if lines cannot be attributed well above chance, the
  voices are not distinct yet. Budget aphorism — at most one proverb-style
  line per scene, and at least one principal who speaks plainly.
- **Theme budget.** Any thematic sentence or motif gets a locked maximum
  number of uses (default shape: plant, one echo, payoff). Never explain in
  dialogue what the film has already dramatized; end scenes on action or
  image where possible.
- **Ambiguity protection.** An ambiguous or supernatural figure gets a
  locked target: the two readings the audience must still hold at the end.
  One strong confirming beat is allowed; every other beat stays
  interpretable both ways, with no in-world documentary evidence settling it.
- **Runtime changes.** If target runtime moves more than ~15% from the
  script's timed total, re-edit structure first — merge or remove whole
  beats. Never absorb a large change by uniform compression, and distrust
  symmetry: repeated blocks vary in length by dramatic weight.
- **Pacing budget** is recorded now, not discovered in the edit
  (`references/verify-gate.md`): target runtime, shot-length budget,
  inter-line gaps, marked pauses, total dead-air budget.
- **Beat Book before script lock.** A script alone does not let the user
  feel pacing, look and dialogue, so the screenplay is reviewed together
  with a Beat Book: a functional graphic-novel document — superficially a
  graphic novel, actually a judgment tool — showing the major beats in
  large panels, all dialogue exact in speech bubbles with clear tails to
  the speaker, and labels for characters, locations, setting information,
  fictive-world date and time, and important objects, with margin notes
  for plants, echoes, payoffs, structure, who-knows-what and pacing. It
  is not the storyboard, which comes later and does shot construction,
  and its panels are never identity, set or scale anchors. Approval of
  script and Beat Book together locks the script; the reference bible is
  built next. Any script change after that — story, theme, dialogue,
  character, creature, location, object, scale or style guidance —
  triggers a fresh review of the whole script and a recreation of the
  Beat Book including its images, regenerated to the latest guidance.
  Reused panel art after a script change is a defect: stale images
  silently contradict the script they illustrate.

## Step 2 — Build the reference bible and lock everything

Full discipline in `references/reference-bible.md`; locks in
`references/locks-and-dialogue.md`. In short:

- **Reference bible first.** Numbered reference images for every character,
  animal, location, important object, prop state and lighting state —
  roughly ten times the reference density a human studio would build,
  because the generator internalises nothing. Every character, however
  small, and every important object gets a detailed reference sheet before
  its first appearance. Each entry states canonical scale relative to a
  standing adult.
- **Character lock.** One exhaustive description per character — age band,
  build, face shape, hair, facial hair, skin tone, eyes/brow, expression
  register, wardrobe item by item — pasted **verbatim** into every prompt,
  never paraphrased. Designs simple and distinctive at silhouette level.
  Never anchor to a real person's likeness, and never use face-swap tools
  to force consistency; both make drift worse.
- **Set & census lock.** One verified master plate per location (a cast
  plate with established characters in locked positions when they appear),
  a written floor plan as a checklist of fixed facts, and a census stated
  in every prompt, positively and negatively: exactly how many people exist
  in the film, exactly who is in this shot, furniture counts included. The
  identical master plate is the first reference on every generation call
  for that location. Close-ups are not exempt.
- **Surface and colour lock.** One flat colour (and one repeatable texture
  or none) per surface, tabled before stills — plus a measured canonical
  colour record per location, because colour is owned by post, never by
  the generator.
- **Voice lock.** One canon voice per character, locked before animation:
  a clean reference performance the user has approved. The generator
  invents a new voice per take; every line is cast and converted to the
  canon voice (Step 4).
- **Five locks in every prompt:** character identity sentence, wardrobe and
  hero props, one lighting sentence, voice description, and camera lock
  (locked-off camera for any shot with a face; moves only on faceless shots).

## Step 3 — Stills gate, then a canary

Generate a still for every shot before any animation. Fix duplicate or
missing faces, stray logos or text, wrong props, lost costume details and
geography drift at the still stage, where fixes are cheap. Do not animate
a failed still. Audit every plate for pictorial contamination before it
leads a generation — a plate's decorative imagery imports as literal objects.

Then generate **one canary shot** — the returning character's first
appearance, or the hardest dialogue shot — and run the full audit on it.
Only when the canary passes do the remaining shots generate. A systemic
anchor failure then costs one generation, not a whole episode.

**Prompt lint before every generation call:** master plate first; faces
exactly as in the reference; census positive and negative; floor-plan facts
restated ("never swap sides"); prop negatives for the location; language
lock on dialogue; no-text ban beside the quoted line and in the closing
block; relative scale stated; every reference in the stack normalised to
exactly the target aspect ratio (the generator draws output aspect toward
its references). A prompt missing an item is not sent.

**Generation discipline:** pace generation (at most ~3 concurrent lanes,
roughly 10–12 generations per minute combined), work bulk runs from a
checkpointed list, and stop the run on a rate-limit or upstream failure
rather than bursting retries. Parallelism is spent freely on checking,
assembly and verification — only generation is rationed.

## Step 4 — Dialogue: one mouth in generation, not one person in the film

Full construction in `references/locks-and-dialogue.md`. The settled route:

1. **Native generation.** Each dialogue performance is generated natively,
   picture and voice together, the character actually speaking the line —
   lips and jaw moving through the words. Never prompt "mouth closed" for
   a dialogue shot. Post-hoc lip-sync engines are not the route; they
   modulate a mimed performance instead of replacing it.
2. **True singles, dialogue-only sound.** A dialogue performance is
   generated with only the speaker visible and dialogue as the only sound —
   no ambience, effects or music in the take, because the generator binds
   any prominent sound to the one visible mouth. Every other sound is a
   separate stem added in post.
3. **Silent coverage.** Listener reactions, over-shoulder shots, two-shots
   and inserts are generated as complete silence (no dialogue text anywhere
   in the prompt; native audio discarded). In the edit, lines carry across
   coverage with L-cuts and J-cuts so people are seen affecting each other.
   Hard limit: during any part of a line window, no non-speaker's mouth is
   visible at all — back-turned, turned away, out of frame, or genuinely
   occluded. A visible closed, distant or blurred mouth fails.
4. **Off-camera lines are never generated inside a picture take.** Silent
   picture plus a separate voice stem, mixed in post at a placed offset.
5. **Casting and canon conversion.** Generate multiple takes; filter by
   transcript exactness, articulation strip (frames every ~0.4s showing
   changing mouth shapes), pitch proximity, voiceprint similarity, and an
   accent/prosody listen — conversion fixes timbre, not accent. Convert
   every non-canon take to the canon voice with timing-preserving
   speech-to-speech conversion (Seed-VC is the proven tool) so native sync
   survives untouched. Transcript-gate source takes before converting.
   Garbled words are redone automatically, never delivered.
6. **Natural speech rate, budgeted before generation.** Budget every line
   at a natural delivery pace — roughly 110–150 words per minute for a
   measured register, 130–160 for ordinary conversation, never planned
   above 170 — plus breath and reaction time. The clip must be long
   enough for its line at that pace; if it is not, split the line across
   coverage, lengthen the clip, or generate picture silent and voice
   separately. Never instruct or allow the generator to fit a long line
   into a short clip, and never time-stretch dialogue to fit a board, a
   runtime target or a clip length: runtime yields to natural speech.
   State the pace in every dialogue prompt ("natural unhurried pace, about
   130 words per minute, full breaths, no rushing").
7. **Staging that makes gates achievable:** close-up or medium close-up for
   dialogue, locked camera, one beat per dialogue shot (entrances and prop
   business get their own silent shot), invented names embedded in a full
   sentence with a phonetic respelling from the first take, explicit
   language lock in every dialogue prompt, and clear head/tail room so no
   line is clipped by a shot boundary.

## Step 5 — Verify gate: measure every clip, then the assembled film

Full gate in `references/verify-gate.md`. A clip passes only if every check
is measured and logged: transcript word-for-word (and complete inside the
edit window), pitch against the canon voice, speech rate in words per
minute (110–165 passes for a measured register; 166–185 is flagged and
listened to; above 185 fails; above 220 stops delivery), colour against
the canonical record within tolerance, real motion, appearance and accent,
cast count, speaker articulation, prop continuity, layout checklist,
identity verdicts on equal-scale face crops. No axis is ever banked — a
take that passed the face gate proves nothing about the next take; gate
every axis on every take.

Before delivery, the **assembled film** passes: continuity strip across
the whole film, speaker audit for every line window, speech-rate audit
(per-line words per minute in the final mix, median and maximum reported),
pacing audit (shot lengths, gaps, longest information pause, dead air), colour
tolerances per shot, sync gate (audio displacement over 80 ms fails;
a transcript check does not prove sync), full trace audit of the mix,
verified captions, and one full watch-and-listen pass end to end. Present
the cut with its receipts and name any known weakness. Never report an
unmeasured cut as verified, and never report a non-speech sound as present
on meter evidence alone — it is heard, or it is stated unverified.

Log every failure with a failure-class tag (identity-drift, layout-drift,
census-extra, prop-leak, speaker-misbinding, language-switch, sync, …).
When a class repeats, amend the process with a prevention — a change to
how shots are built, not only a new check.

## Step 6 — Edit, sound, assembly

- **No dead moments.** Every assembled second holds meaningful action, a
  meaningful reaction, or a silence the script names. Trim to the beat:
  enter late, leave early. Generator handles are waste, not footage.
- **Sound is designed, then timed against the locked dialogue cut.**
  A cue sheet at script stage (ambience, effects, significant sounds,
  music: moment, reason, placement, level relative to dialogue). After
  picture and dialogue lock, every post layer is timed against the final
  rendered picture, action sounds placed at the measured frame of the
  pictured action. Stems stay separate: dialogue, Foley, ambience,
  significant sounds, music. Effects are real recorded Foley, never
  synthesised pops or bonks; an annoying effect fails even if it is the
  right event at the right level.
- **Music last**, under dialogue, levels and ducking by the numbers
  (`references/sound-music-captions.md`). Master true peak ≤ −1 dBTP;
  web delivery −14 LUFS integrated, measured and logged.
- **Assembly integrity:** never join segments with stream-copy concat —
  it displaces audio at the joins. Decode and re-encode both streams onto
  one timeline, pad segment audio to the frame-rounded video duration,
  verify sample-aspect-ratio 1:1 and intended display aspect on every
  final, then run the sync gate on the assembled file.
- **Captions** built in post from the verified transcript, timed to
  measured line windows, burned into finals (white bold, dark outline,
  bottom-centre, readable on a phone) with a matching .srt. Verify one
  extracted frame per caption before delivery.

## Step 7 — Delivery

- Native landscape and native vertical finals, each captioned, each
  sync-gated, each under a **new filename** — a corrected file sent under
  the same name can be replayed from a cached copy of the broken version.
- Credits card checked against a checklist: title, director, writer,
  cast/voice credits, music credit. If an answer is open, hold delivery.
- After uploading anywhere, open the live public page and verify title,
  description, thumbnail and visibility exactly as a viewer sees them
  before reporting the post as live. Form state alone is not proof.
- Keep one project folder per film holding the locked script, Beat Book,
  reference bible, storyboard, reels and finals, so every deliverable is
  in one findable place. After the user approves the final film and the
  project closes, delete superseded drafts — old script versions, stale
  Beat Books and panels, failed takes, intermediate assemblies — keeping
  the locked script, final Beat Book, reference bible, storyboard, shot
  log and approved finals. Never delete the only copy of approved work,
  and never delete drafts while a verdict is pending.

## Working documents

Keep from day one, in plain Markdown: a project document (script and
Beat Book status, canon ledger, locks, surface table, colour record, cue
sheet, open questions with owners) and a shot log (every shot, its gate
measurements including speech rate, its trims, its verdict). Templates in `references/templates.md`. Good
documents are what let production resume after an interruption.

## References

- `references/paintbox-anime.md` — the default visual style: rules, prompt
  formula, surface lock, failure gate.
- `references/paintbox-realism.md` — the earlier realistic style, retired
  for film; kept as the record of where the discipline came from.
- `references/reference-bible.md` — settei, background boards, storyboard,
  10x reference density, scale lock. (The frame-by-frame production route
  this discipline came from is retired; the bible is what survives.)
- `references/locks-and-dialogue.md` — set/census/identity/colour/speaker
  locks, dialogue construction, canon-voice conversion, prompt lint.
- `references/verify-gate.md` — per-clip measurements, assembled-film
  audits, pacing and sync gates, failure classes.
- `references/sound-music-captions.md` — stems, music by the numbers,
  audio-first option, captions, loudness.
- `references/templates.md` — project document, canon ledger, surface and
  colour tables, shot log, credits checklist.
- `references/limitations.md` — drift, dialogue, volume, measurement and
  story risks, what the process is and is not good for, and what will
  still go wrong. Read before committing to a production.
