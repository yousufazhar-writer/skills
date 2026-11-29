# Skills by Yousuf Azhar

Reusable Agent Skills from Yousuf Azhar's work with his Muse assistant,
Chotoo. Each skill is a folder with a `SKILL.md`. Each also has a
human-readable guide on yousufazhar.com — the guide explains, the skill
instructs your agent.

**Distribution model:** the website is the primary home — each guide page
offers a one-click zip download and the raw `SKILL.md`, no account of any
kind needed. This GitHub repo is the backup copy, kept in sync. Friction
for the reader beats tidiness for the maintainer.

## The skills

| Skill | What it does | Guide |
|---|---|---|
| `muse-film-production` | End-to-end film production with Muse Image + Muse Video: script lock, character/set/surface/voice locks, stills gate, dialogue pilot, measured verify gate, music-last mix, native landscape + vertical delivery. The process behind *The Empty Handi* (2026), a 46-minute feature from a single prompt: 540 finished shots, 2,136 clips generated, 1,494 stills, 173 dialogue lines verified word-for-word. Watch it: https://youtu.be/l-Cotiis8lQ | https://yousufazhar.com/ai-film.html |
| `editing-without-writing` | Literary editing as an editorial eye only: stage detection, cold-reader pass, global-before-local feedback, rule-breaks flagged with evidence, mechanical fixes listed one by one — and never a word of the author's prose drafted or rewritten. For fiction, memoir, essays. | https://yousufazhar.com/ai-editing.html |

## Install

**With the skills CLI** (Claude Code, Codex, Cursor, and 40+ other agents):

```bash
npx skills add yousufazhar-writer/skills --skill muse-film-production
npx skills add yousufazhar-writer/skills --skill editing-without-writing
```

**With Muse:** give your Muse the skill's folder (or its `SKILL.md`)
and say: "Save this as a skill with this name and follow it when I ask."

**By hand:** copy the skill folder into your agent's skills folder.

## Start small

Do not start with a feature. Start with one 2–3 minute scene. That teaches
you and your agent the whole pipeline — style, voices, editing, sound —
in an afternoon. Then build in reels of 5–10 minutes.

## Licence

CC-BY-4.0. Credit: Yousuf Azhar and Chotoo.
