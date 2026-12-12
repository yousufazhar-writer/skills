# Paintbox Anime — Visual Style

The default style of this process, from *The Empty Handi*: the Paintbox discipline — flat
colour, few objects, locked surfaces — drawn as anime instead of realism.
Purpose: consistency. A simple flat design can be repeated the same way in
every shot. Photographic detail cannot.

## Rules

| ID | Rule |
|---|---|
| PA-1 | Within this style: anime only. Never live action. Never photorealism. Never a mix of anime and live action in one film. |
| PA-2 | Flat colour first. Every surface is one locked flat colour. Shading is simple anime cel shading, or none. |
| PA-3 | One simple repeatable texture per surface, or no texture. No photographic mottling, weathering, stains, grain noise, or one-off variation. |
| PA-4 | Few objects. A set contains only the objects the script names. No background clutter, posters, or decoration the script does not name. |
| PA-5 | Locked wardrobe. Each character wears the same plain outfit, in the same flat colour, in every shot, unless the story gives a reason to change it. |
| PA-6 | Landmarks and places keep their true shape, reduced to the simplest anime form. Example: Charminar is still Charminar, with ornament removed. |
| PA-7 | Faces and designs are simple and distinctive at silhouette level. Renderers hold coarse traits steady and improvise fine detail, so fine detail is not part of the design. |
| PA-8 | Colour and neutral black-and-white may switch inside one film when the switch serves the story. Record the choice, per scene, in the project document before production. Black-and-white means neutral, with no warm or sepia tint, unless the user asks for a tint. |

## If production starts from a supplied photo or image

1. Treat the supplied image as source material, not as the final look.
2. Convert it into Paintbox Anime before any production use.
3. Keep the subject, composition, and meaning of the source image.
4. Remove photographic texture, shading, and detail during the conversion.
5. Show the user the converted version at the stills gate before animation.

## Prompt formula

Use this structure for every still and clip prompt. Fill in every bracket.

```text
Anime film still, Paintbox Anime style, [landscape 16:9 / vertical 9:16].
Flat colour, simple cel shading, clean shapes.
Set: [set name] — nearly bare, far simpler than a real place.
Surfaces: [surface = one flat colour, from the project's Surface Lock table].
Objects in frame, and nothing else: [numbered list of script-named objects only].
Characters: [one exhaustive locked description per character, pasted verbatim].
Action: [the one meaningful action of this shot].
No live action, no photorealism, no photographic texture, no ornament,
no pattern, no extra objects, no extra people, no subtitles, no captions,
no on-screen text.
```

## Surface Lock table (required for every project)

Write this table in the project document before generating stills.
One row per surface.

| Set | Surface | Flat colour | Texture |
|---|---|---|---|
| Example: apartment | wall | flat yellow | none |
| Example: apartment | door | flat blue | none |

## Failure gate — when a still or clip fails

A still or clip fails, and is regenerated, if any one of these is true:

- It looks like live action or a photograph.
- It contains an object the script does not name.
- It contains ornament, pattern, or photographic texture.
- A surface colour differs from the Surface Lock table.
- A character's outfit differs from the locked wardrobe.
- A character's design drifts from the locked description.
- It contains burned-in subtitles, captions, or any on-screen text.

Fix failures at the still stage, where fixes are cheap. Do not animate a failed still.
