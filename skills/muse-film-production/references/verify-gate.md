# The Verify Gate — Measure Every Clip

Never pass a clip on how it looks. Measure it, log the measurements in the
shot log, and pass or re-roll on the numbers. A clip that looks right often
has the wrong words, the wrong voice, or a frozen frame.

## Per-clip checks

- **Transcript.** Transcribe every spoken line (Whisper or equivalent) and
  check it against the script word-for-word. Re-roll when the words fail
  twice, or move the line off-camera. Also check completeness at word level
  against the take itself: the first word must start after the edit window
  opens and the last word must end before it closes — a window can open
  mid-line and pass a script check while the film starts mid-sentence.
- **Pitch.** Measure the median pitch of each spoken line against the locked
  voice for that character. Re-roll when it drifts outside a narrow band
  around that voice. (In one earlier production, pitch wandered across a
  whole cut while the words still passed.)
- **Speed.** Check each line's speed against the locked delivery. Flag
  sped-up or high-pitched lines before assembly, not after the user hears them.
- **Brightness.** Compare each clip's brightness against its approved
  reference still with a histogram check. Re-roll or grade when the clip is
  materially brighter or darker than its neighbours.
- **Motion.** Sample frames across each clip to confirm real motion. Reject
  a clip whose image freezes while its audio continues.
- **Appearance and accent.** Compare each character's appearance against the
  reference pack stills, and listen to each line against the locked voice
  sample for accent drift. Never pass a clip on transcript and face alone.

## Cast, speaker, and prop audits

- **Cast count.** Count heads frame by frame in every clip against the shot's
  cast list. Fail the clip when any character is extra, duplicated, or
  missing; regenerate with a locked camera.
- **Speaker check.** Verify the speaker of every line inside that line's time
  window: the named character's mouth moves while every other visible
  character's mouth stays closed. A correct transcript does not prove the
  right character spoke. If a regeneration keeps putting the line in the
  wrong mouth, block the non-speaking character away from camera or hide
  that face, then recheck the fixed clip the same way.
- **Props.** Check key props in every second of dining and table scenes.
  Fail the clip when food, a bowl, or a held object vanishes or appears
  between frames. After any one failure, sweep the other scenes that share
  the set and props — the same drift usually appears in more than one shot.

## Pacing trims, before assembly

- Transcribe every clip and write the edit plan before assembly, with head
  and tail trims chosen shot by shot.
- Trim heads to about 0.6 seconds of pre-roll and tails to about 2.0 to 2.2
  seconds of reaction. Cut measured dead air after a line instead of
  delivering flat full-length clips.
- Time subtitles, music, and stingers from the edit plan, never from the
  untrimmed clips.
- Bake any dialogue offset into the audio stem itself as leading silence.
  Never rely on a delay filter chained into a trim filter — that chain can
  silently drop the offset. Verify sync after mixing by comparing word
  onset times against subtitle cues at several landmark lines across the
  film, and log those measured onsets.

## Full trace audit, before delivery

Never deliver a cut on spot checks alone.

- Measure every spoken line in the final mix: level, start, and end span.
  Flag any line that sits well below the other lines or under the music,
  and fix the mix rather than noting it.
- Map the peak architecture of the whole mix. Check whether one loud event
  forces the whole mix down and leaves dialogue and music several decibels
  too quiet for the rest of the film.
- Check the climax against its music source: confirm the music under the
  climax actually carries energy at that timestamp.
- Scan the full mix for pops and bursts outside the dialogue and music,
  and repair any burst before delivery.
- Build a contact sheet of frames across the whole film and review it for
  faults single-shot checks miss: a prop that teleports between shots, a
  face or posture that drifts inside one shot, a reframing jump, brightness
  that wanders from shot to shot.
- Watch and listen to the whole final cut once, end to end, after the
  measurements. Record the audit results in the shot log so the delivered
  cut carries its receipts.
