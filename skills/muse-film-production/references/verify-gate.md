# The Verify Gate — measure every clip, then the assembled film

Never pass a clip on how it looks. Measure it, log the measurements in the
shot log, and pass or re-roll on the numbers. A clip that looks right often
has the wrong words, the wrong voice, the wrong speaker, or a frozen frame.
No axis is ever banked: gate every axis on every take, lock gates first.

## Per-clip checks

- **Transcript.** Transcribe every spoken line and check it against the
  script word-for-word, in the locked language. Also check completeness at
  word level against the take itself: first word after the edit window
  opens, last word before it closes — a window can open mid-line and pass a
  script check while the film starts mid-sentence.
- **Pitch and speech rate.** Median pitch of each line in a narrow band
  around the canon voice — sped-up audio often rises in pitch, so a clip
  sharply above that character's median is flagged for listening. Speech
  rate is measured, never eyeballed: speech start and end from word
  timestamps or voice-activity detection, script words counted, words per
  minute computed and logged per line. For a measured register, 110–165
  wpm passes; 166–185 is flagged and listened to; above 185 fails and is
  fixed before assembly; above 220 is absurd-speed failure and stops
  delivery. A correct transcript does not prove natural delivery, and a
  total runtime matching the board proves nothing — sped dialogue hides
  inside normal runtime when pauses are added around it. Fix by
  regenerating longer or splitting the line across coverage, re-voicing
  at natural pace over silent picture, or — only when mildly fast — a
  pitch-preserving slow-down that is then re-measured. Never time-stretch
  speech to hit a runtime.
- **Voiceprint and accent.** Similarity against canon within the healthy
  band, plus an accent/prosody listen. Numbers alone never pass a line.
- **Colour.** Per-shot Lab transfer to the canonical record, then re-sample:
  ΔL ≤ 3.0, Δa/Δb ≤ 2.0, named surfaces ΔE00 ≤ 4. Before/after logged.
  Brightness outliers against neighbours are re-rolled or corrected in post.
- **Motion.** Frames sampled across the clip show real motion. Reject a
  frozen picture with continuing audio.
- **Identity, layout, census, props.** Full-size start/middle/end frames:
  face crops at equal scale against the bible anchor (per-character
  PASS/FAIL, everyone in frame); layout checklist item by item; headcount
  and furniture counts against census and floor plan; key props in every
  second of table scenes, and a sweep of other scenes sharing the set after
  any one failure — the same drift usually appears in more than one shot.
- **Speaker articulation.** Frames every 0.2–0.4s across each line window:
  the speaker's mouth changes shape through the words; no non-speaker mouth
  appears in any sampled frame. A correct transcript does not prove the
  right character spoke.
- **Scale.** Subject size measured against humans in frame, perspective
  accounted for. A subject reading as a different size class fails outright.
- **Text.** No burned-in subtitles, captions, logos or readable text in any
  generated shot. Captions are added in post to finals only.

## Pacing lock — time is measured too

What is not measured drifts to the tool's default: untrimmed generator
clips concatenated whole make the film's rhythm the generator's clip length.

- **Budget at script stage:** target runtime; most shots 2–7s in short
  drama, any shot over ~8s containing an internal beat change every 2–4s;
  inter-line gap 0.3–0.4s (max 0.5s); at most 2–3 marked dramatic pauses
  of 0.9–1.5s and one climax pause up to 2.0s; total dead air ≤ ~12% of
  runtime. A structure whose shot count × clip length exceeds the target is
  re-planned before generating.
- **Trim pass at assembly — never raw concatenation.** Enter late, leave
  early: head trim 0.2–0.5s before the line/action (first shot 0–0.2s;
  first word or action by 1.0s, hook by 3s), tail 0.3–0.5s after, key
  reactions may hold 0.5–1.0s. Cut measured dead air instead of delivering
  flat full-length clips. Time captions, music and stingers from the edit
  plan, never from untrimmed clips. Bake any dialogue offset into the audio
  stem as leading silence — never rely on a delay filter chained into a
  trim filter, which can silently drop the offset.
- **Information time, not clock time.** A pause is any stretch with no new
  line, no story event and no beat change, whether or not ambience or music
  plays under it. Any unmarked information pause over 1.5s fails. A
  deliberate hold is a marked pause spending from the same budget, declared
  at script stage, never invented at assembly to excuse a long take.
- **Pacing audit on the assembled film:** per-shot durations, every
  inter-line gap, longest pause, total dead air, and the five longest
  information pauses with timestamps and what fills them. The delivery
  message reports measured runtime, average shot length and longest pause.

## Sync gate — audio and video on one timeline

- Never join segments with stream-copy concat: it rewrites audio and video
  timestamps independently and displaces audio by a different amount at
  nearly every join. Join by decoding and re-encoding both streams onto one
  timeline (concat filter in one pass, chunked if memory requires, or
  demuxer with full re-encode — never stream copy).
- Every segment file's audio duration must equal its video duration
  exactly. Video rounds up to whole frames while audio stops at the trim
  length; that per-segment difference accumulates across joins and no join
  method repairs it. Pad audio to the frame-rounded video duration, verify
  per segment with a probe, then join.
- Gate every assembled cut by cross-correlating its audio against source
  audio per segment: **any measured displacement over 80 ms fails the cut.**
  A transcript check proves words are present and in order; it says nothing
  about where audio sits against picture. Join-frame stills do not prove
  sync either. Where a mux replaces one stream, report per-shot A/V skew;
  ±1 frame is the acceptable bound.
- Verify sync after mixing by comparing word onset times against caption
  cues at several landmark lines, and log those measured onsets.
- End every scale/overlay/pad filter chain with square pixels (SAR 1:1),
  build any fill background by cover-crop, and probe-verify SAR and display
  aspect on every final before delivery. Audit generated clips at full
  size, never on small preview tiles.

## Assembled-film delivery gate

Nothing reaches the user until the assembled film — not only individual
shots — passes: identity verdicts, layout checklist, census, dialogue
exactness and language from the full-film transcript, speaker audit for
every line window, speech-rate audit (per-line words per minute in the
final mix, fastest lines listed, median and maximum stated), prop lock,
canon negatives, continuity strip, colour
tolerances, pacing audit, sync gate, captions verified frame-per-caption,
and the full trace audit below. Any failure loops internally: regenerate,
re-audit, reassemble, re-verify. A film with a known failed shot is never
delivered, and a progress update never presents a failed shot as done.

## Full trace audit

- Measure every spoken line in the final mix: level, start, end span. Flag
  any line well below the others or under the music; fix the mix.
- Map the peak architecture: one loud event must not force the whole mix
  down and leave dialogue and music too quiet everywhere else.
- Check the climax against its music source: the music under the climax
  must actually carry energy at that timestamp.
- Scan the full mix for pops and bursts outside dialogue and music.
- Contact sheet of frames across the whole film for faults single-shot
  checks miss: teleporting props, drifting faces, reframing jumps,
  wandering brightness.
- Watch and listen to the whole final cut once, end to end, after the
  measurements — on the assembled file, including its ending, not only
  isolated stems. Record results in the shot log; the cut carries receipts.

## Failure classes and prevention

Log every failed shot with a class tag: identity-drift, layout-drift,
occupant-swap, census-extra, prop-leak, name-collapse, language-switch,
symbol-leak, dialogue-garble, speaker-misbinding, tint/exposure-drift,
pacing-drag, sped-dialogue, phantom-audio, sync. When a class repeats — twice in one
production or across productions — stop, root-cause it, amend the process
with a **prevention** (a change to how shots are built, not only a new
check), and verify the prevention on the next production. If the user
catches a defect that shipped, the root-cause targets the gate: why did the
check miss it, and what measurement is added so the gate catches that class
itself next time. Consult the register at every pre-flight.

Pre-flight prevention, every production: animate from the cast plate;
dialogue hardening from the first take; every line budgeted at natural
speech pace with a clip long enough to hold it; prompt lint; one canary
shot fully audited before the rest generate.
