# Sound, Music and Captions

Removing non-dialogue sound from generation never makes sound an
afterthought. Sound is designed at script stage and timed against the
locked dialogue cut.

## Stems and order of work

- **Cue sheet at script stage:** every ambience bed, effect, significant
  sound and music cue — intended moment, dramatic reason, placement, level
  relative to dialogue. Silent, listener and cutaway shots are held long
  enough at staging for discrete sounds to land.
- **Dialogue-only generation** (see `locks-and-dialogue.md`): dialogue takes
  carry dialogue and nothing else. Generator-native audio on non-dialogue
  shots is discarded.
- **After picture and dialogue lock**, watch the assembled dialogue-only
  cut in full and time every post layer against that final rendered
  picture: action sounds placed at the measured frame of the pictured
  action (frame strip, never by ear or energy peak alone), ambience as a
  continuous bed across cuts, music entering only after dialogue lock.
  Any picture change after lock forces an audio reconform.
- **Stems stay separate** in the delivered production files: dialogue,
  Foley, ambience, significant sounds, music. Any layer can be re-timed or
  re-levelled without touching picture or dialogue. The assembled film with
  the full mix — not isolated stems — gets the ear verdict.

## Speech rate — natural pace is a gate, not a preference

Budget every line at natural delivery before generation (roughly 110–150
words per minute measured, 130–160 conversational, never planned above
170) and give it a clip long enough to hold it with breath and reaction
time. Never fit a long line into a short clip and never time-stretch
dialogue to hit a board or runtime. Measure words per minute per line on
every clip and again in the assembled mix: 110–165 passes for a measured
register, 166–185 is flagged and listened to, above 185 fails, above 220
stops delivery. Report median and maximum in the delivery receipts.

## Non-speech events and effects

- A scripted event (a scream, a crash, a bell the story turns on) is built
  as a dedicated single-event clip, extracted to its own stem, placed at
  the measured picture moment, with the music bed ducked under its window
  and the shot held long enough for it to complete. Present in the asset is
  not present in the film: verify in the assembled ending.
- **Never verified by meter or transcript.** A peak proves loudness, not
  identity. The isolated event is heard and approved, or stated plainly as
  unverified at delivery.
- **Effects must never be annoying.** Fight and impact sounds are real
  recorded Foley (body hits, cloth, scuffles, falls), never synthesised
  pops, bonks or boings. Any effect with a sharp repetitive transient
  pattern is rejected at casting, not mixed lower. Slapstick timing comes
  from placement and rhythm, never cartoon sound design. Listenability is
  part of the verdict.

## Music by the numbers

Dialogue is the anchor: D = the per-line RMS dialogue is normalised to.
All music levels are dB relative to D.

- Build and verify the entire non-music mix first — dialogue, ambience,
  effects, silence — including proving no tonal bed baked into ambience
  reads as music. Add music cues last, only where the script puts them.
  Music never obscures dialogue; level changes are planned in the cue
  sheet, never random dips or pumping.
- Underscore under dialogue: −12 dB rel D (band −10 to −15; dense,
  percussive or lyric-bearing music −15 or deeper). Featured music with no
  dialogue: −4 dB rel D (band −6 to 0), toward dialogue's space, never
  above it. Ambience: −16 dB rel D (band −15 to −20).
- Ducking begins 0.4s before the first syllable, ramps down over 0.3–0.5s
  equal-power, releases ~0.3s after the last syllable over 0.8–1.5s. Never
  pump inside a sentence; gaps under ~1.2s stay ducked. Ride by automation;
  sidechain only if unavoidable (3–6 dB, 15–30 ms attack, 250–500 ms release).
- Fades equal-power by default; sneak entrances 2–4s, scene tails 3–5s,
  final fade to zero exactly at the last frame, endpoints on musical phrase
  boundaries where the track allows. Entrances motivated — on a cut, masked
  under a louder sound, or pre-lapped — never mid-line unducked.
- If music masks a voice at equal level, carve the pocket first: dynamic
  −2 to −4 dB scoop at 1–3.5 kHz before dropping the whole bed.
- Peaks/loudness: master true peak ≤ −1 dBTP; the film's loudest event is a
  story event and music peaks stay ≥3 dB below it; web delivery −14 LUFS
  integrated (dialogue-anchored −24 to −27 LUFS for broadcast/festival),
  measured and logged.
- Audit before delivery: per-line music-to-dialogue ratios against the
  bands; music envelope checked for pre-dip timing/depth and fade shapes;
  peak architecture; integrated LUFS. Any rule bent is written down with
  its reason — unwritten exceptions do not ship.

## Audio-first option — no music, spatial, heard blind

A named choice for a production, not the default: no music at all, so the
viewer feels physically with the characters; music sits the viewer outside
the world.

- **Blind Listen Gate:** before picture lock, a listener who has never seen
  the film must retell place, terrain, animal, physical state and plot in
  order from sound alone. If they cannot, the sound fails.
- Every shot gets a sound script: surface, distance, the one
  information-carrying sound, weather state, perspective class
  (character-locked vs world), azimuth and distance start → end. Dialogue
  and the protagonist's own Foley never flip on a cut; world sources shift
  gently and never 180° on a reverse angle. No dead audio moments.
- Layer hierarchy rel dialogue anchor: dialogue 0 dB; intimate Foley −3 to
  −8 dB; ambience −20 to −16 dB. Protect the 1–4 kHz dialogue band by
  ducking ambience/Foley before broadband reduction. Ambience beds are
  decorrelated multichannel or ambisonic — mono copied across channels
  fails — and sources pass a spectrogram audit for hum and anachronistic
  noise where the world requires it.
- Masters: binaural (headphones, primary), 5.1 set for theatre, and a
  deliberately mixed stereo Lo/Ro — never an unchecked auto fold-down —
  each measured for loudness and true peak after fold-down, stems separate
  per format. Audit includes stem null test, phone-simulation pass, and
  position verification; a source that stays centred while the camera
  passes it fails.

## Captions — every final version

- Built in post from the verified transcript and speaker audit — exact
  locked lines, spelled as scripted — never from an unchecked automatic
  pass. Story-bearing non-speech events captioned in brackets, e.g.
  [screaming]. Review cuts stay uncaptioned; the captioned render is final.
- Timed to measured line windows in the assembled film, tightened to
  audible start/end. Reading speed checked: average near 146 words per
  minute, no cue over ~200.
- Burned into final landscape and vertical renders: white bold text, dark
  outline or box, bottom-centre, inside the picture area, large enough to
  read on a phone. A matching .srt saved beside the finals.
- Gate: extract one frame per caption from the finished render and verify
  the right words sit under the right moment, spelled exactly. A final
  without verified captions is not deliverable. Generated shots, by
  contrast, must contain no text at all — the no-text ban sits adjacent to
  the quoted line in every dialogue prompt.
