# Delivery and project constraints

Read this reference for every generated or edited image. These are project-level requirements, not general claims about Chinese painting.

## House art-direction defaults

- Default to a global 大写意 field: broad calligraphic strokes, condensed forms, differentiated wet and dry ink, broken ink, flying white, and decisive simplification.
- When recognition or meaning needs precision, use one primary 工笔 or controlled-line focal zone and let it transition gradually into the surrounding 大写意 field through reduced line density, looser contour, larger brush scale, and greater absorbency.
- Default all unpainted paper or silk reserve to bright neutral white. Texture may be extremely subtle neutral gray only. Do not use cream, ivory, beige, tan, sepia, patina, foxing, stains, edge yellowing, or an overall warm glaze.
- Keep warm pigments such as ochre inside deliberately painted forms; do not let them tint the support or overall white balance.
- An explicit user request for a different execution mode or support tone overrides only the corresponding house default. Do not infer yellow paper from `Song-influenced`, `Yuan-influenced`, `paper`, `silk`, `traditional`, or `antique subject`.

## Structural reserve

- Give visible reserve a compositional job: air, light, water, mist, distance, silence, or a breathing interval.
- State where reserve connects to an edge, passes between forms, or balances the principal ink mass.
- Do not enforce a percentage. A token fringe, uniform pale wash, blurred background, or erased halo does not count.
- In dense narrative or architectural scenes, preserve internal corridors or pockets through sky, water, courtyards, mist breaks, or group intervals.

## Brand removal

- Remove all visible branding from generated or edited results, including brand names, wordmarks, logos, slogans, trademark symbols, promotional copy, copyright or credit strips, and branded watermarks.
- Reconstruct each cleaned area from the surrounding scene, object material, or selected painting support. Do not replace branding with another brand, parody, look-alike lettering, or pseudo-text.
- Preserve non-brand subject information while cleaning branded regions: identity, pose, geometry, object count, material, spatial relationships, crop, and value structure remain invariant unless the user requests another change.
- Requested original inscriptions and fictional seals are not branding; handle them under [inscriptions-and-seals.md](inscriptions-and-seals.md).
- Preserve other non-brand functional text only when the user explicitly authorizes it and exact rendering is feasible.

## Timestamped, non-overwriting delivery

- Never overwrite an earlier image. Every final filename controlled by this skill must end with a UTC timestamp immediately before the extension: `<descriptive-stem>-YYYYMMDDTHHMMSSmmmZ.<ext>`.
- Create the timestamp when saving or copying the selected final artifact. Use UTC with milliseconds.
- Preserve a user-supplied directory or filename stem and insert the timestamp before the extension. If the path already exists, create a fresh timestamp.
- Treat backend UUIDs and temporary filenames as intermediates. A delivered project copy receives the timestamped name; leave the source intact unless the user explicitly asks otherwise.
- Timestamp multiple variants independently and report every delivered path.
- Keep the timestamp out of the prompt, pixels, inscription, seal, visible metadata, and watermark.

## Usage declaration

- Treat images generated through this skill as intended for personal, non-commercial use only.
- State `Usage: non-commercial use only` in the final handoff, outside the image.
- This statement is not legal clearance, a transfer of rights, or a claim that branding cleanup removes third-party rights.

## Final inspection

Before delivery, verify:

- subject invariants and requested count/placement;
- complete brand cleanup and coherent reconstruction;
- a readable global 大写意 field plus any justified focal precision;
- structural reserve with a visible job;
- bright neutral-white support with no warm cast unless explicitly overridden;
- credible paper/silk response without a pasted texture overlay;
- no unrequested text, signature, seal, frame, mounting, watermark, or invented object;
- exact authorized text, if any, character by character.

For scenery, also verify that broad ink masses, omitted secondary detail, and reserve dominate over literal window grids, façade tracing, photographic reflections, and watercolor-filtered rendering. Make one targeted correction at a time.
