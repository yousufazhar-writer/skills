---
name: muse-film-production
description: Produce a complete short film with Muse — Muse Image for stills and Muse Video for clips — from screenplay to verified final cut. Use when the user asks their Muse agent to make, direct, animate, or edit a film, movie, short film, or video story, or asks how an AI-made film was produced. Covers locking characters, sets, surfaces and voices before animation, a stills approval gate, a dialogue pilot, a measured verify gate for every clip, music-last mixing, and delivering native landscape and vertical versions.
license: CC-BY-4.0
metadata:
  author: Yousuf Azhar and Chotoo
  version: "1.1.0"
  source-film: "The Empty Handi (2026) — https://youtu.be/l-Cotiis8lQ"
---

# Muse Film Production

Make films with **Muse Image for all stills and Muse Video for all clips only**.
Do not substitute another image or video generator as a primary, fallback, or rescue tool.

This process produced a 46-minute feature, *The Empty Handi* (540 finished shots
from 2,136 generated clips and 1,494 stills, 173 dialogue lines verified
word-for-word). It scales down: start with a 2–3 minute scene, then build in
reels of 5–10 minutes approved one by one.

## The gates — ask the user only here

1. **Script** — full screenplay approved before any production.
2. **Stills** — a still for every shot approved before any animation.
3. **Dialogue pilot** — one hardest shot (tightest close-up, longest line)
   approved before producing the rest.
4. **Final cut** — presented with its verify-gate receipts.

Do all retakes, checks, and re-rolls between gates without asking about each one.

## Step 1 — Lock everything before generating any clip

- **Script lock.** Full screenplay first. No production until it is approved.
- **Style lock.** Use a simple, repeatable visual style. Photorealism drifts
  from shot to shot; a flat-colour anime style holds together. The reference
  style for this skill is Paintbox Anime — see `references/paintbox-anime.md`.
- **Character lock.** Write ONE exhaustive description per character — age
  band, build, face shape, hair (cut, length, colour mix), facial hair (exact
  shape and coverage), skin tone, eyes/brow, expression register, and full
  wardrobe item by item. Paste that description **verbatim** into every still
  and clip prompt. Never paraphrase it between shots. Keep designs simple and
  distinctive at silhouette level: renderers hold coarse traits steady and
  improvise fine detail.
  - Do NOT anchor a character to a real person's likeness.
  - Do NOT use face-swap tools to force consistency. Both make drift worse.
    Consistency comes from a generic design + verbatim description discipline.
- **Set lock.** Draw a simple floor plan and generate an empty master plate of
  each set. Name the fixed geography: which wall holds the windows, which
  holds the door, where the main furniture sits and how it is oriented.
  Generate every shot in that set from the master plate. Fail any shot where
  a window becomes a door, furniture rotates, or geography drifts between shots.
- **Surface lock.** A table listing every surface in every set and its one
  flat colour and texture (or none). Every still and clip is checked against it.
  Template in `references/templates.md`.
- **Voice lock.** Lock ONE voice per character before animation. The clip
  generator invents a new voice, accent, and pace per take. The user auditions
  takes and picks ONE canon performance per character (a clean line, ~5–8s);
  every other line must match it or be re-rolled. Never let each clip invent
  its own voice.

## Step 2 — Stills gate

Generate a still for every shot before any rendering or animation. Fix
duplicate faces, missing faces, stray logos, wrong props, and lost costume
details at the still stage, where fixes are cheap. Do not animate a failed still.

Use the prompt formula in `references/paintbox-anime.md` for every still and clip.

## Step 3 — Dialogue pilot

Decide the dialogue route before rendering and state the trade-off plainly.
For any shot that will carry dialogue, generate the performance as a
**speaking** performance: the prompt asks for the character to speak, lips and
jaw moving naturally and clearly as if delivering the line. Never prompt
"mouth closed" or "does not speak" for a dialogue shot — a sync pass then has
to invent every mouth shape and warps the whole face instead.

Pilot the route on the hardest shot at final resolution and grade, and get
the user's verdict before producing anything else.

## Generation discipline — one at a time, probe first

The video provider runs out of daytime capacity and fails generations with
upstream errors (502/503). When that happens, a parallel burst burns the
whole batch. Generate clips strictly one at a time, sequentially, never in
a parallel burst. Make the first generation of a run a probe: on the FIRST
upstream error (502/503) in a run, stop generating for that run entirely,
log a provider-overload stand-down, finish bookkeeping, and try again next
run. Content or integrity refusals are not upstream errors — handle those
under the standing refusal rule, not by standing down.

## Step 4 — Verify gate: measure every clip

A clip passes only if every check is measured, logged in the shot log, and
passed. The full gate, with thresholds and the cast/speaker/prop audits, is
in `references/verify-gate.md`. In short:

- Transcript of every spoken line matches the script word-for-word.
- Median pitch of each line sits in a narrow band around the locked voice.
- Line speed is natural — not sped up or slowed down.
- Brightness matches the approved still (histogram comparison).
- Frames sampled across the clip show real motion — reject a frozen picture.
- Appearance matches the reference pack; listen for accent drift.
- Cast count, speaker check, and prop continuity all pass.

Log every gate result with its measured values. Present each cut with its
receipts, and name any shot that passed with a known weakness. Never report
an unmeasured cut as verified.

## Step 5 — Edit, sound, and assembly

- **No dead moments.** Every assembled second holds meaningful action, a
  meaningful reaction, or a silence the script names on purpose. Cut every
  other gap. Trim heads to ~0.6s of pre-roll and tails to ~2.0–2.2s of reaction.
- **Music last.** Build and verify the entire non-music mix first — dialogue,
  ambience, effects. Add music cues only where the script puts them, after
  dialogue lock, always under dialogue and never covering it. Music level
  changes are planned in a cue sheet, never random dips or pumping.
- Assemble only clips that passed the gate. Apply one unified grade.
- Master true peak ≤ −1 dB. Delivery loudness −14 LUFS integrated for web.
- Run a full trace audit before delivery: every line measured in the final
  mix, a contact sheet of frames across the whole film, and one full
  watch-and-listen pass end to end. Record the results in the shot log.

## Step 6 — Delivery

- Deliver TWO native versions of every finished film: landscape, and
  vertical 1080×1920. Neither is a crop of the other.
- Deliver every revised file under a NEW filename — a corrected file sent
  under the same name can be replayed from a cached copy of the broken version.
- Check the credits card against a checklist before delivery: title,
  director, writer, cast/voice credits, music credit.
- After uploading anywhere (YouTube, etc.), open the live public page and
  verify title, description, thumbnail, and visibility exactly as a viewer
  sees them before reporting the post as live. Form state alone is not proof.

## Working documents

Keep from day one, in plain Markdown: a project document (script, locks,
surface table, per-scene colour/black-and-white choices) and a shot log
(every shot, its gate measurements, its trims). Templates are in
`references/templates.md`. Good documents are what let production resume
after an interruption without starting over.

## References

- `references/paintbox-anime.md` — the visual style: rules, prompt formula,
  surface lock, and failure gate.
- `references/verify-gate.md` — the full measured verify gate, cast/speaker/
  prop audits, pacing trims, and the pre-delivery trace audit.
- `references/templates.md` — project document, surface lock table, and
  shot log templates.
