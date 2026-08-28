# Inscriptions (题款) and seals (印章)

Read this reference only when the user requests a title, poem, signature, colophon, inscription, or seal. These elements participate in the composition; they are not automatic decorations.

## Default and authorization

- Default to no inscription, signature, colophon, or seal.
- Use the user's exact supplied wording whenever text must appear.
- If the user asks for an original inscription without supplying words, keep it concise and identify it as newly written; do not misattribute it to a historical poet or painter.
- Never invent or reproduce a historical artist's signature, studio seal, or ownership/collector seals as if they authenticated the generated work.
- Do not add random pseudo-Chinese characters.

## Prompt the inscription

Specify all of the following that matter:

```text
Text (verbatim): "<exact Chinese text>"
Reading order: <vertical columns right-to-left | another explicit order>
Script character: <seal | clerical | regular | running | cursive>
Placement: <reserved area and alignment>
Scale and ink: <subordinate/accent; dry/wet; dark/light>
Constraints: render exactly once; no extra characters; no invented signature
```

Choose script by function and tone rather than at random:

- regular script for clarity and restraint;
- running script for a literati, conversational rhythm;
- cursive only when expressive energy matters more than easy reading;
- seal script mainly for seal design or an explicitly archaic title treatment;
- clerical script for a broad, formal, archaizing character.

Avoid large headline typography unless the requested object is a poster rather than a painting.

## Place text as part of the composition

- Put an inscription in intentional reserve, not over the focal face, bird, flower, roofline, waterfall, or major brush rhythm.
- Let column height, line density, and ink weight balance the painted mass.
- In a hanging-scroll composition, a side or upper reserve may work; in a handscroll, inscription and image can relate sequentially. These are options, not fixed templates.
- Do not fill every empty area. Preserving silence may be more coherent than adding text.

## Direct seals

- Use cinnabar-red seal paste with a carved, irregular impression rather than a crisp digital icon.
- Keep artist-name, studio, or leisure seals visually subordinate. One restrained seal is often enough; use more only when the user has a reason.
- Place the seal in relation to the inscription or as a small counterweight to the painting mass.
- Preserve readable text only when the exact seal characters are supplied. Otherwise use a clearly fictional, non-authenticating mark and say so.
- Avoid oversized bright-red squares, repeated stamps, border stamps, and museum-style collector-seal accumulation unless explicitly requested for a study or pastiche.

## Exact-text workflow

Image models may render Chinese characters incorrectly. When exact wording matters:

1. Generate the painting with a clean reserved area and no text.
2. Add the inscription and seal in a dedicated edit with the exact text repeated in the prompt.
3. Inspect every character, order, duplication, and extra mark.
4. If it is still incorrect, keep the clean painting rather than claiming the text is accurate; use a deterministic typography/compositing workflow when the user authorizes one.

For edits, repeat: `change only the inscription/seal area; preserve the painting, composition, and all subject details unchanged`.
