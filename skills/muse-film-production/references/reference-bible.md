# The Reference Bible — design documentation before generation

> The frame-by-frame production route this discipline came from — every
> frame rendered one by one at 24 fps, all on ones, each frame specified
> and independently checked — is **retired**. It was piloted, it failed the
> eye, and picture production is video clips generated from locked
> references and approved key stills. What survives, and what this file
> governs, is the design-documentation half: a video generator holds
> nothing between clips, so consistency is bought by building the design
> documentation first and anchoring every generation to it.

## The design documentation

1. **Settei (model sheets)** — the design bible. For every character:
   front/side/back turnaround, head studies, expression sheet, hand
   studies, height-comparison chart against every other character, costume
   construction (how garments fasten, fold and layer), fixed colour
   palette with named colours per surface. For every location:
   establishing design, floor plan, reverse angles, key props in place,
   lighting states. For every significant object: design sheet with
   proportions, materials, and every story state (closed, open, held,
   damaged — one sheet per state).
2. **Background boards** — finished background paintings per location per
   lighting state, made before any generation, so characters move through
   a world that already exists and never repaints itself.
3. **Storyboard** — the approved board; every shot's framing, action and
   dialogue timing come from it, never invented at generation time.

## The reference library — a reference image for everything

- Before any picture is generated, build a **reference bible**: numbered
  reference images for every sheet, board, prop state, lighting state and
  approved key still. Expect hundreds of images for a short film. Building
  it is production work, not overhead.
- **The 10x density rule.** A human animator internalises a design after
  drawing it dozens of times; the generator holds nothing between
  generations. An AI production needs roughly ten times the reference
  images a human studio would — and the unit is the **pack, never the
  single sheet**:
  - *Characters:* 6+ turnaround views; 10–14 expressions per principal;
    story poses; costume-construction breakdown; face/eyes/hands
    close-ups; face lighting variants for every lighting state; scale
    shots against other principals and a doorway. A character who appears
    in a second visual register (e.g. black-and-white) gets the whole pack
    in that register too.
  - *Creatures:* full turnaround, anatomy and surface studies, gear on
    and off, gait and story poses, weather/state variants, mounted scale
    shots. A creature whose function is a progression (a flock thickening
    from specks to total coverage) gets density studies at each stage.
  - *Objects:* minimum three angles, an in-hand scale shot, and **every
    story state** the object passes through. State errors are the most
    common continuity failure, so states are references, not prompts.
  - *Settings:* master wide, reverse, high and low angles, doorway point
    of view, detail tiles of every fixed story element, every lighting
    state, and a simple floor plan with story elements numbered. Paired
    settings that must match across registers are built to identical
    geometry across all angles.
  - *Ambient life:* background creatures, crowds and recurring extras get
    their own sheets. Anything generated repeatedly must be anchored once,
    or it will be reinvented every generation.
  - *Sky and world elements:* suns, moons, weather and other recurring
    elements get their own pack, modelled on chosen real references where
    they exist. The generator's decorative defaults — crescent moons,
    ringed planets, smooth fantasy discs, lens flares, doubled suns — are
    banned unless the design explicitly calls for them. An unanchored sky
    is reinvented, decoratively, in every night shot.
  - *Organisation:* every image carries an ID in one system (category
    prefix + number + suffix). The bible's index is the master map: ID,
    subject, view/state, scenes served. A subject whose pack cannot hold
    its design consistently across its own references is a failed design —
    redesign at bible stage, never during production.
- **Every character, animal and important object gets a sheet before its
  first appearance** — minor roles with the same rigour as leads. The sheet
  rides on every generation call where that subject appears, with its
  verbatim description in the prompt. The per-shot identity audit covers
  everyone in frame, not only principals.
- **Scale lock.** Every character, creature and important object carries a
  canonical size stated relative to a standing adult (for example, a real
  rat beside a standing man reaches mid-shin at most). Every prompt
  featuring the subject states the relative size in words; every take
  audit measures the subject against the humans in frame. A bible entry
  without a scale line is incomplete.
- **Every generation cites its references:** character sheet, background
  board, prop sheet and the shot's approved key still are attached to the
  call. A generation made without its reference set is invalid and is
  discarded, however good it looks.
- **Identity re-anchors to the bible, never to a drifted output.** For a
  new character, the original sheet is the anchor. For a returning
  character in a series, a verified frame from the previous episode's
  finished footage is filed in the bible as the canonical anchor — each
  fresh interpretation of source artwork is a different person, and
  consistency with a new plate is not identity. Identity verdicts are made
  on face crops at equal scale, side by side with the anchor.
- **Aspect-normalise every reference.** The video generator draws output
  aspect toward the aspect ratios of attached references. Before firing,
  crop/normalise every reference in the stack to exactly the target aspect
  (separate copies; originals never altered), so no competing anchor exists.
- **Audit every plate before it leads.** A plate's decorative imagery
  imports as literal objects, and a plate can depict the very shape it is
  meant to prevent. Repair contamination by image edit before firing.
- **Bulk builds are generation work:** at most ~3 concurrent lanes,
  roughly 10–12 generations per minute combined, checkpointed from an ID
  list, and a rate-limit response stops the run — never retry around it.
