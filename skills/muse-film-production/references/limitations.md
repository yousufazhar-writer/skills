# Limitations, Risks and Benefits — Read This First

This process makes real films finishable by one person working with an AI
assistant. It does not make a video generator reliable. Every rule in this
skill exists because the generator failed at something specific, repeatedly,
and most rules **reduce** a failure rather than eliminate it. Read this
before committing to a production, and tell the user the relevant parts
before they commit: a film made this way is a long chain of locks,
measurements and re-rolls, not a prompt that returns a movie.

## The core problem: drift

A video generator remembers nothing between clips. Every take it re-invents
the face, the room, the voice, the colour, the cast count and who is
speaking. That is drift, and it is the single biggest trouble in this kind
of filmmaking. Nothing in this process removes it; the locks, reference
bible and verify gate exist to catch it and force re-rolls until a take
holds.

The largest consequence is stylistic: **this process avoids hyper-realism
and live action, and works in a flat anime style instead.** A photoreal
face, photographic texture and realistic light give drift a thousand
details to change, and the audience notices every one. A simple flat-colour
design with a distinctive silhouette can be repeated recognisably from shot
to shot. That is a real creative constraint, not a taste preference: if the
user's film needs photoreal people, live-action realism, or a real person's
likeness, this is the wrong process, and no amount of locking in this skill
will make it the right one. Face-swap tools and anchoring to a real likeness
were tried as fixes and make drift worse, not better.

Even in anime style, drift still happens inside the locks: a character
returns slightly off-model, a room's geography swaps sides, an extra person
appears, a prop changes state, colour shifts between neighbouring shots.
The mitigation is measurement against the bible, master plate, census and
colour record on **every** take — a take that passed yesterday proves
nothing about the next one — plus re-rolling from the locked references,
never chaining forward from a drifted output. Expect some shots to need
several attempts, and a few to need restaging into a form the generator can
hold.

## Dialogue is the hardest part

Generators put lines in the wrong mouth, invent a new voice, accent and pace
every take, garble words, and bind any prominent sound — music, ambience,
an effect — to the one visible mouth. The mitigation is construction, not
hope: **one mouth in frame at a time during generation.** Each line is
generated as a true single with dialogue as the only sound; listeners,
over-shoulders and two-shots are generated silently, with no non-speaker
mouth visible at all during a line, and the line is carried across that
coverage in the edit with L-cuts and J-cuts. Each take is then cast by
measurement — exact transcript, pitch, voiceprint, accent — and converted
to one locked canon voice per character.

Know the residual costs. Conversation is assembled, not performed together,
so overlapping dialogue, interruptions and two people reacting in the same
generated moment are effectively unavailable; the edit has to manufacture
that interplay. Voice conversion fixes timbre, not accent or performance,
so a take with the wrong accent is a re-roll, not a repair. Post-hoc
lip-sync engines are not a rescue route: measured, they modulate a mimed
performance instead of replacing it, and warp on close-ups. And a correct
transcript proves only that the words are present — it proves nothing about
the speaker, the voice, the mouth, or sync. It does not prove the line was
spoken at a natural speed either: generators fit long lines into short
clips by speeding delivery up, and a film can pass every transcript check
with dialogue nobody can listen to. The mitigation is a speech-rate gate —
every line budgeted at a natural pace before generation, measured in words
per minute on every clip and again in the assembled cut, and fixed above
threshold before delivery. Runtime yields to natural speech, never the
reverse.

## Volume: many generations per finished shot

Budget for retries as the normal case. The feature this process comes from
took 2,136 generated clips and 1,494 stills to yield 540 finished shots —
roughly four clips generated for every shot in the film — plus about 15,000
quality-control frames inspected. A short scene is proportionally cheaper
but not exempt: multiple takes per line, a still for every shot before
animation, a reference bible at roughly ten times human-studio density, and
generation paced to respect rate limits, with a rate-limit response stopping
the run rather than being retried around. The benefit inside that cost is
where the failures happen: a still-stage fix is cheap, a canary shot fails
before a whole episode does, and bulk checking and assembly can run in
parallel even though generation is rationed. What the process cannot do is
make generation itself fast or free; time and generation budget are real
production constraints, and a feature is a serious commitment, which is why
the skill insists on starting with one 2–3 minute scene.

## Measurement burden

Almost nothing can be passed by looking at it. Every clip is measured —
transcript, pitch, voiceprint and speech rate, face against the bible on
equal-scale
crops, room against the floor plan, headcount against the census, colour
against a measured record within tolerance, motion, props, speaker
articulation — and the assembled film is measured again: continuity strip,
speaker audit, pacing audit, colour per shot, captions frame by frame, and
a sync gate where audio displaced more than 80 milliseconds from picture
fails the cut however good it looks. This is the price of the consistency
the process achieves, and it is mostly assistant labour, but it is not
optional labour: skip the measurements and drift ships. It also means the
user must accept verdicts from numbers — a take they like can fail, and a
cut that "looks fine" is not verified until it is measured and watched end
to end.

## Time, sound and shape defaults

- **Pacing.** Unmeasured time defaults to the generator's clip length:
  padded heads and tails, long gaps, dead air. The pacing lock budgets
  shot lengths, inter-line gaps, pauses and total dead air, and the audit
  measures them on the assembled film. Mitigation, not elimination —
  rhythm still has to be cut into the film, shot by shot.
- **Sound binding.** Because the generator binds prominent sound to the
  visible mouth, dialogue takes carry dialogue only. Ambience, effects and
  music are separate stems built and timed in post against the locked cut,
  music last and under the voices. That is more post-production work than
  prompting for a finished-sounding clip, and it is not skippable.
- **Aspect and vertical.** The generator draws output aspect toward the
  aspect of its reference images, so every reference is normalised to the
  target aspect before generation. A native vertical version is a second
  composed production, not a crop of the landscape one — budget for it as
  such, or consciously choose to deliver one orientation.
- **Captions are post work.** Generated shots must contain no text at all —
  generated lettering is unreliable and contaminates shots — so captions
  are built from the verified transcript, burned into each final version
  with a matching .srt, and checked frame by frame. Accurate captions are
  achievable; free captions are not.

## Story-level risks

The generator is not the only source of drift. A script approved from
text alone is approved without feeling its pacing, look or dialogue, which
is why approval is given on the script together with a Beat Book — the
beats in panels, dialogue in speech bubbles — and why any later script
change recreates that Beat Book, images included, instead of leaving stale
panels illustrating a superseded script. Long scripts contradict
themselves — timelines, object origins, cast size — unless a canon ledger
is locked and every block is audited against it. Character voices blur into
one voice unless a voice bible is enforced and attribution-tested. Theme
gets explained in dialogue long after the film has shown it, unless theme
lines are budgeted. An ambiguous or supernatural figure gets settled by
accidental documentary evidence unless the two readings the audience must
hold are locked and every beat is checked against them. And changing the
target runtime late, then compressing everything uniformly, flattens the
film; structure has to be re-edited instead. These are writing risks the
process manages with documents and audits; it cannot supply the story, the
judgement, or the taste, and a locked process will faithfully produce a
well-measured film of a weak script.

## What this is good for — the benefits

- **A lone maker plus an assistant can finish real films** — features
  included — without a cast, crew, locations or a studio pipeline, as long
  as the film can live in a flat, repeatable style.
- **Failures are moved to where they are cheap:** script contradictions to
  the ledger audit, visual errors to the stills gate, systemic problems to
  one canary shot, dialogue problems to casting measurements before
  assembly.
- **Consistency is repeatable, not lucky.** Locks, a reference bible,
  verbatim character descriptions, master plates, census prompts and canon
  voices mean a returning character, set or voice can be re-established
  across scenes and episodes by procedure.
- **The start-small path teaches the whole pipeline** — style, voices,
  editing, sound, captions, both orientations — on one short scene before
  real money and time are committed, and reels of 5–10 minutes keep every
  approval gate human-sized.
- **Quality claims are checkable.** The verify gate produces receipts —
  transcripts, measurements, audits — so "finished" means measured, not
  hoped.

## What it is not good for, and what will still go wrong

Not good for: photoreal or live-action-look films; real people's likenesses;
crowd scenes and large casts the census cannot hold; overlapping, improvised
or interruption-driven dialogue; precise physical performance, choreography
or lip-sync to existing audio; readable text inside the picture; a fast,
cheap, one-prompt turnaround; or any production where nobody will do the
measurement work.

Even run well, expect: takes that drift despite every lock and must be
re-rolled or restaged; voices that convert in timbre but not accent;
colour and pacing that pass only after correction; sync that fails on the
assembled film after passing per clip; rate limits that stop a run;
captions, vertical versions and sound stems that take real post time; and
occasional shots where the honest answer is to change the staging, the
style choice, or the scene — because the generator cannot hold what was
asked. The process turns those from film-killing surprises into budgeted,
measured production work. It does not turn them off.
