---
name: photo-to-chinese-painting
description: Art-direct or transform raster images as historically informed Chinese painting (中国画/国画), with a bright-white support and global da-xieyi field by default. Use for text-to-image briefs, photo-to-painting edits, targeted revisions, and prompt writing across landscape, figure, flower-and-bird, gongbi, xieyi, mogu, ink, color, inscriptions, and seals; do not use for authentication, appraisal, conservation treatment, or scholarly inscription translation.
---

# Chinese Painting Art Direction

Convert a user brief or source image into a coherent Chinese-painting specification, then generate or edit the image through `$imagegen` when an image is requested. Use English for workflow and constraints; retain Chinese domain terms where translation would flatten meaning. Match the user's language in the final response and in explanatory prompt text.

This skill has two deliberate house defaults: a bright neutral-white support and a global 大写意 field. Treat them as art-direction preferences, not universal claims about Chinese painting. A user's explicit request for another execution mode or support tone overrides the relevant default.

## Load only the references needed

- For every art-direction task, read [references/chinese-painting-principles.md](references/chinese-painting-principles.md).
- For a source photograph or raster edit, also read [references/photo-technique-selection.md](references/photo-technique-selection.md).
- For historical tendencies, genres, or execution modes, read [references/style-atlas.md](references/style-atlas.md).
- For composition, brushwork, ink, color, format, or material decisions, read [references/composition-and-brushwork.md](references/composition-and-brushwork.md).
- Read [references/terminology-glossary.md](references/terminology-glossary.md) when a term is ambiguous, unfamiliar, mistranslated, or important to the result.
- Read [references/inscriptions-and-seals.md](references/inscriptions-and-seals.md) only when text, a signature, a colophon, or a seal is requested.
- Use [references/prompt-recipes.md](references/prompt-recipes.md) only for ready-to-adapt examples; never import their subject details into another request.
- For any generated or edited image delivery, read and follow [references/delivery-and-project-constraints.md](references/delivery-and-project-constraints.md). Prompt-only work does not need this reference.

## Relationship to imagegen

- Load and follow `$imagegen` for tool choice, source-image handling, output paths, iteration, and asset delivery.
- Use the built-in image generation tool by default. Use another path only when the user explicitly chooses it or `$imagegen` requires it.
- Treat an image that must remain recognizable as an edit. Treat an image used only for mood, palette, or brush language as a reference, not the edit target.
- Label each supplied image as `edit target`, `style reference`, or `supporting/compositing input`.
- If the user asks only for a prompt, return the finished prompt and do not generate an image.

## Workflow

1. **Classify the request.** Identify text-to-image generation, photo transformation, targeted edit, iteration, or prompt-only work.
2. **Read the evidence.** Inspect every edit target. Record only visible facts: subject, count, identity, pose, geometry, viewpoint, depth, dominant edges, material, atmosphere, color, and any text or branding.
3. **Lock invariants.** Separate facts that must survive from areas that may simplify. For edits, preserve identity, anatomy, object count, defining silhouette, viewpoint, crop, and important spatial relationships unless the user requests otherwise.
4. **Choose a coherent painting stack.** Decide independently:
   - intent: new work, historical evocation, contemporary reinterpretation, or faithful photo translation;
   - genre: 山水, 人物, 花鸟, 界画/器物, 博古, 清供, or a compatible combination;
   - execution mode: default global 大写意, with one optional 工笔 or controlled-line focal zone when recognition requires it; replace this hierarchy when the user explicitly requests 工笔, 小写意, 白描, 没骨, 界画, 青绿, or another coherent mode;
   - historical tendency: only when requested or genuinely useful;
   - format and support: handscroll, hanging scroll, album leaf, fan, or ordinary digital frame; paper or silk behavior on a bright neutral-white base by default.
5. **Design the image.** Establish 主宾, 开合, 疏密, 虚实, movement, focal hierarchy, and the role of unpainted support. Choose line, ink, texture strokes, and color from the subject's structure rather than from decorative vocabulary.
6. **Handle text deliberately.** Default to no inscription, signature, colophon, or seal. If requested, reserve space before generation and use the exact-text workflow.
7. **Build the prompt.** Use the schema below, omitting fields that do not improve the result.
8. **Generate or edit.** For variants, change one meaningful art-direction axis per variant: composition, brush language, color system, format, or degree of abstraction.
9. **Inspect and correct.** Compare the result with the user brief, source invariants, the house defaults, and the quality checks below. Make one targeted correction at a time.
10. **Deliver.** Follow the project delivery reference for branding cleanup, file naming, support tone, and usage declaration.

## Prompt construction

Use English field labels for stability and Chinese terms for domain precision. Values may follow the user's language.

```text
Use case: <stylized-concept | style-transfer | precise-object-edit>
Primary request: <user intent, normalized without adding narrative>
Input roles: <Image 1: edit target; Image 2: style reference> (if any)
Protected invariants: <identity, pose, count, geometry, viewpoint, crop, relationships>
May simplify: <repetition, incidental texture, non-focal background>
Painting stack: <genre + execution mode + optional historical tendency>
Technique hierarchy: <global 大写意 by default; one optional controlled focal zone; transition>
Format and support: <scroll/album/fan/digital frame; paper/silk response>
Support tone: <bright neutral white by default; subtle neutral texture; no warm cast>
Composition 经营位置: <主宾, 开合, 疏密, 虚实, focal placement, spatial logic>
Structural reserve 留白: <what unpainted support represents; location; edge connection; relation to principal ink mass>
Brush and line 用笔: <中锋/侧锋, line tempo, pressure, dry/wet, calligraphic character>
Ink 用墨: <浓淡干湿, 积墨/破墨/泼墨 only when useful>
Texture 皴法: <one suitable family, or none>
Color 设色: <ink-only, light color, mineral color, mogu color masses, source-derived accents>
Inscription and seals: <none, or exact authorized text and placement>
Brand cleanup: <regions and reconstruction plan, for image work>
Constraints: <what must not change or appear>
Avoid: <three to six likely, task-specific failure modes>
```

Do not fill every field mechanically. A concise prompt with a coherent stack is better than a catalogue of admired terms.

## Quality checks

- **气韵与主势:** the image has a readable movement and energy, not random splatter or uniform detail.
- **骨法用笔:** lines and masses show intentional pressure, tempo, direction, and dry/wet variation; they do not resemble repeated digital stamps.
- **应物象形:** defining anatomy, species, geometry, and silhouette remain credible at the requested level of fidelity.
- **随类赋彩:** color supports material, season, hierarchy, and chosen tradition rather than copying photographic saturation indiscriminately.
- **经营位置:** 主宾, 疏密, 虚实, and the focal path are legible; 留白 performs a visible compositional role rather than appearing as a token border or white halo.
- **House defaults:** the field reads primarily as 大写意 at normal viewing size, and all unpainted support reads bright neutral white without cream, yellow, beige, sepia, or antique cast, unless explicitly overridden.
- **Technique coherence:** gongbi is not vector outlining, xieyi is not carelessness, mogu is not airbrush blur, and qinglü is not neon fantasy color.
- **Historical honesty:** a period or artist reference is translated into observable traits and never presented as an authentic historical object.
- **Text integrity:** no invented pseudo-Chinese, signature, or seal; requested exact text is verified character by character.

## Constraints

- Preserve the user's specificity. Complete a sparse brief conservatively; do not invent people, buildings, animals, props, poems, symbolism, or narrative events.
- Treat dynasty, school, genre, execution mode, format, and support as separate axes. Combine them only when compatible.
- Do not use a named artist unless the user asks. Even then, describe the relevant visual traits and do not add that artist's signature or seals.
- Do not equate 中国画 with yellow paper, sepia, random red stamps, generic bamboo, cranes, mountains, or theatrical fog.
- Do not conflate 中国画 with Japanese sumi-e, nihonga, or ukiyo-e unless the user explicitly requests a hybrid.
- Do not stack 大写意, 工笔, 没骨, 界画, 青绿, several 皴法, and multiple dynasties as decorative labels. Start from the house default, then add or replace only what the subject and request justify.
- Do not call digitally generated texture authentic paper, silk, mineral pigment, or historical workmanship. Describe it as an evocation or visual response.

## Sparse-brief defaults

- Use a global 大写意 field: broad calligraphic strokes, condensed forms, differentiated wet and dry ink, broken ink, flying white, and deliberate omission.
- Protect one recognition-bearing focus with 工笔 or controlled fine line only when identity, anatomy, species, architecture, or designed geometry requires it. Transition gradually back into 大写意.
- Render the support and all true reserve as bright neutral white, with only extremely subtle neutral-gray fiber or weave.
- Give 留白 a job—air, water, mist, light, distance, silence, or rhythmic pause—and connect it to the composition rather than leaving a token margin.
- Add no inscription, signature, seal, border, mounting, or antique damage unless requested.
