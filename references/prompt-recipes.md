# Prompt recipes

These are complete examples, not the default amount of detail for every request. Preserve the user's words and add only decisions that materially improve the image. Every recipe inherits `Support tone: bright neutral white paper or silk; extremely subtle neutral-gray texture only; no cream, yellow, beige, sepia, antique, or warm cast`. Warm pigments mentioned below stay inside painted forms and never tint the reserve.

Match the user's language in prompt values. Keep stable field labels in English and preserve Chinese technical terms when their English equivalents are lossy. The Chinese and English examples below demonstrate both patterns.

## Sparse brief to default da-xieyi landscape

User brief: `雨后黄山，一间小屋`

```text
Use case: stylized-concept
Asset type: vertical hanging-scroll image
Primary request: 雨后黄山与一间山中小屋
Painting language: 大写意水墨山水，重气势、湿润空气与笔墨节奏；新作
Technique hierarchy: 山石、松林和雨气以大写意概括；小屋作为唯一辨识焦点，仅在屋顶与门窗使用少量控制线，不做整幅工笔
Format and support: 竖幅，半生熟宣纸水墨淡彩，不加装裱边框
Composition and space: 将近中景山体收拢成偏下的一团主墨势；天空、云气和山谷断处形成连贯留白；远山只留两三笔淡墨
Structural reserve: 未着墨宣纸表示雨后空气、云和距离；从上缘贯入山腰并穿过远近山体，平衡下部主墨团
Brushwork and ink: 浓淡破墨与宽阔皴擦写山体，松树以焦墨数笔点出；屋舍仅用必要结构线保持可辨
Color: 水墨为主，仅以极淡花青和赭石提示湿润气息
Inscription and seals: none
Constraints: exactly one modest hut; no people unless requested; no calligraphy; no seal; no border; no watermark
Avoid: evenly filled gray sky, token blank margins, detailed foliage everywhere, photographic haze, fantasy peaks, random splashes
```

## Explicit Song-influenced landscape

User brief: `宋画意蕴的雨后黄山，一间小屋`

```text
Use case: stylized-concept
Asset type: vertical hanging-scroll image
Primary request: 雨后黄山与一间山中小屋
Painting language: 宋画意蕴的水墨山水；新作，不仿冒古画
Format and support: 竖幅，水墨设色纸本，不加装裱边框
Composition and space: 高远法为主；主峰偏左，山腰云气截断山体；近景松树形成墨色重心，小屋安置于中景坡脚并保持清晰；远山以淡墨退去；天空、云和水汽形成结构性留白
Brushwork and ink: 近景松干以焦墨勾写；山体用披麻皴结合淡墨积染，局部岩面略用干笔；墨色由近浓远淡
Color: 水墨为主，仅以极淡花青和赭石提示雨后湿润气息
Inscription and seals: none
Constraints: exactly one modest hut; no people unless requested; no calligraphy; no seal; no border; no watermark
Avoid: photographic haze, sepia filter, fantasy peaks, random ink splashes, neon color
```

## Yuan-literati variant

```text
Use case: stylized-concept
Asset type: album-leaf painting
Primary request: 雨后山居，一间茅屋
Painting language: 元代文人山水意蕴，重书写性与内在节奏；新作
Format and support: 横向册页，纸本水墨
Composition and space: 平远与深远结合；疏林、缓坡和远岫层层展开；茅屋微小但可辨；大片水面与湿雾留白
Brushwork and ink: 干湿并用，以书法性用笔组织树石；缓坡用披麻皴，局部积墨；远景惜墨
Color: 墨色为主，极淡赭色可选
Inscription and seals: none
Constraints: quiet, spare, constructed rather than photorealistic; no added figures; no fake aging
Avoid: monumental palace-like grandeur, dense decorative detail, random red seals
```

## Blue-green landscape

```text
Use case: stylized-concept
Asset type: vertical decorative art image
Primary request: 春日群山与江流
Painting language: 青绿山水，严谨山体结构与层层设色
Format and support: 竖幅，绢本设色感
Composition and space: 江流从近景引向深远群峰；山势清晰，楼阁仅作小尺度点景；天空、水面和云气保留连贯的未着色绢地以分隔层次
Brushwork and ink: 墨线先立骨架，皴染保持可见；石青石绿般的矿物色分层覆盖而不遮死结构
Color: 克制的石青、石绿与少量赭石；不自动加金
Inscription and seals: none
Constraints: traditional mineral-color behavior; no text; no seal; no frame
Avoid: neon cyan, game-concept glow, photographic sky, gold overload
```

## Gongbi flower-and-bird

```text
Use case: stylized-concept
Asset type: album-leaf painting
Primary request: 一枝白梅与停栖的绣眼鸟
Painting language: 工笔花鸟，细谨但不僵硬
Format and support: 方形册页，绢本设色感
Composition and space: 梅枝斜入画面形成主势，鸟的头部朝向画内；背景大面积留白
Brushwork and ink: 稳定细线勾勒花瓣、鸟喙、眼圈和羽片；多层薄染塑造体积，枝干保留干笔质感
Color: 白梅以纸绢底色和淡染表现；羽色自然克制
Inscription and seals: none
Constraints: botanically and anatomically plausible; exactly one bird; no extra blossom species
Avoid: vector outline, airbrush gloss, wallpaper repetition, oversized seal
```

## Photo to da-xieyi landscape with reserve

```text
Use case: style-transfer
Asset type: project image
Primary request: 将 Image 1 转化为中国山水画
Input images: Image 1: edit target photograph
Subject invariants: preserve the exact mountain silhouette, building count and placement, shoreline, viewpoint, and crop
Painting language: 大写意水墨淡彩山水，重视主势、气韵与可辨识地貌
Technique hierarchy: 全局大写意；仅在主建筑或一个身份性地貌轮廓上使用必要控制线
Format and support: retain Image 1 aspect ratio; newly painted xuan-paper response; no decorative mounting
Composition and space: preserve the source layout while condensing secondary terrain; turn sky, water, and distant haze into connected unpainted support; keep the main building legible
Structural reserve: leave visible xuan paper connected to an image edge and passing between near and distant masses; it represents air, water, and depth rather than an empty border
Brushwork and ink: map the focal rock planes to a suitable broad texture-stroke family; use concentrated ink only at the principal mass; simplify foliage into a few varied dot-and-stroke groups
Color: retain only subdued local-color cues
Inscription and seals: none
Constraints: change only rendering medium and specified atmosphere; preserve identity, geometry, object count, viewpoint, and major spatial relationships
Avoid: global watercolor filter, paper texture pasted over details, pale wash mislabeled as reserve, token blank margins, halos, invented peaks or trees, text, seals, watermark
```

## Default photo portrait: da xieyi with a gongbi face

```text
Use case: style-transfer
Asset type: portrait image
Primary request: 将 Image 1 转化为中国画人物肖像
Input images: Image 1: edit target portrait
Subject invariants: preserve the person's identity, facial geometry, age, expression, hairline, pose, hands, clothing structure, and crop
Brand cleanup: remove every brand name, wordmark, logo, slogan, copyright or credit strip, and branded watermark; reconstruct each cleaned area from the surrounding clothing, object, background, or painting support; add no replacement or pseudo-text
Painting language: 大写意人物为全局语言，面部为唯一工笔焦点
Technique hierarchy: only the facial oval uses controlled fine contour and layered light wash; hair, hands, clothing, props, and setting use broad wet and dry ink, broken ink, flying white, and abbreviated structure
Format and support: retain Image 1 aspect ratio; semi-sized xuan-paper response
Composition and space: gather the figure and essential props into one principal ink mass; preserve the pose and framing relationships while opening connected reserve around and between secondary forms
Structural reserve: visible unpainted paper represents light and breathing room, reaches at least one image edge, and balances the dark clothing or hair mass
Brushwork and ink: preserve facial geometry with supple fine line; transition outward through reduced line density and larger brush scale; no hard halo at the face boundary
Color: restrained mineral-and-plant-color impression matched to the source
Inscription and seals: none
Constraints: change only the rendering medium, technique hierarchy, reserve, and branded regions; keep likeness and all non-brand defining details unchanged
Avoid: gongbi detail outside the face, equal detail everywhere, pale backdrop mistaken for reserve, beautification, age change, costume redesign, anime features, porcelain skin, random calligraphy, seal, watermark
```

## Dynamic person photo with abbreviated brush

```text
Use case: style-transfer
Asset type: figure image
Input images: Image 1: edit target candid photograph
Primary request: 将 Image 1 转化为减笔水墨人物画
Subject invariants: preserve the person's identity, visible facial geometry, body axis, exact pose, limb count, hand-object contact, contemporary clothing, and crop
Photo evidence: strong diagonal movement and flowing clothing; face is small but readable; background detail is nonessential
Painting language: 减笔人物；面部和手部以克制细线保形，衣服与运动轨迹以宽阔湿墨和少量飞白概括
Format and support: retain Image 1 aspect ratio; absorbent paper response
Composition and space: preserve the source silhouette and direction of movement; simplify only the background into structured reserve and a few pale ink masses
Structural reserve: keep a connected unpainted corridor ahead of the movement and between the figure and background mass; do not replace it with a uniform pale wash
Color: monochrome ink with one restrained source-color accent if useful for recognition
Inscription and seals: none
Constraints: change only rendering medium and background simplification; preserve identity, anatomy, action, clothing, and all visible objects
Avoid: invented historical costume, extra limbs, facial blur, random splatter across the face, calligraphy, seals, watermark
```

## Modern ceramic object photo

```text
Use case: style-transfer
Asset type: album-leaf object portrait
Input images: Image 1: edit target ceramic teapot photograph
Primary request: 将 Image 1 转化为工笔淡彩器物画
Subject invariants: preserve exact silhouette, lid fit, handle and spout angles, openings, decoration, object count, viewpoint, and crop
Photo evidence: rigid designed contour, smooth glazed ceramic, subtle local color, isolated subject
Painting language: 工笔器物，细线立骨，多层薄染表现釉色；新作，不作古董鉴定或仿古损伤
Format and support: retain Image 1 aspect ratio; smooth silk-like surface; no decorative mounting
Composition and space: keep the original placement; use clean reserve around the object and only a restrained grounding wash
Structural reserve: gather the vessel into one focal cluster and leave visible unpainted support around it, connected to the album-leaf edge
Brushwork and ink: controlled contour with natural pressure variation; pale layered washes; reserved highlights rather than photographic glare
Color: match the object's identifying local colors without oversaturation
Inscription and seals: none
Brand cleanup: remove all brand names, logos, label copy, trademark symbols, copyright or credit text, and branded watermarks; reconstruct the cleaned label or packaging area as coherent unbranded ceramic or plain material
Constraints: change only rendering medium and branded regions; preserve all geometry and unbranded motifs exactly
Avoid: altered proportions, invented cracks or reign marks, replacement brands, pseudo-labels, heavy cast shadow, random antiques, text, seals, watermark
```

## Urban scenery photo: default da-xieyi with selective jiehua

```text
Use case: style-transfer
Asset type: horizontal urban-scene image
Input images: Image 1: edit target street photograph
Primary request: 将 Image 1 转化为大写意水墨淡彩城市风景
Subject invariants: preserve the street or skyline layout, building count, defining landmark silhouettes, principal rooflines, bridge/vehicle count and placement, person count, major interactions, horizon, viewpoint, and crop; secondary façade and window detail may simplify
Photo evidence: a scene-scale urban view with repeated straight edges and dense façade detail; recognition depends on the overall silhouette, landmark placement, and spatial order rather than literal surface rendering
Painting language: 大写意城市风景为全局语言；以宽阔干湿墨、破墨、飞白和概括色块组织建筑群，仅在一个主地标或关键结构节点使用少量界画控制线
Technique hierarchy: one principal landmark or junction is the controlled-line focus; line density decreases outward until secondary buildings become abbreviated ink masses, broken contours, and sparse window rhythms
Format and support: retain Image 1 panoramic crop; handscroll-like lateral organization without adding a mounting
Composition and space: preserve the source viewpoint, landmark relationships, and principal silhouette while condensing secondary architecture into two or three ink masses; remove brand and shop names, logos, and advertising, then rebuild those areas as unbranded brushwork and material
Structural reserve: use bright unpainted support as sky, water, courtyard air, street intervals, and gaps between building groups; connect it to an image edge and let it interrupt the dense skyline rather than filling the background with pale wash
Brushwork and ink: broad calligraphic strokes, varied wet and dry ink, broken edges, flying white, and selective accumulated ink at the focal mass; imply repeated windows with a few irregular rhythmic marks instead of complete grids
Color: restrained source-derived light color
Inscription and seals: none
Brand cleanup: remove all branded signage, vehicle marks, logos, advertising copy, copyright or credit text, and branded watermarks; preserve explicitly authorized non-brand navigation or functional text only when exact rendering is feasible
Constraints: change rendering medium, detail hierarchy, reserve, and branded regions; preserve defining silhouettes, counts, placement, viewpoint, crop, and authorized non-brand functional text; do not invent or historicize architecture
Avoid: realistic watercolor, pen-and-wash architectural illustration, photographic sky or reflections, complete window grids, equal fine-line detail across the skyline, global contour tracing, rock texture strokes on buildings, missing subjects, replacement brands, pseudo-signage, calligraphy, seals, watermark
```

## Requested inscription

```text
Use case: precise-object-edit
Asset type: completed hanging-scroll image
Input images: Image 1: edit target painting with an intentionally reserved upper-right area
Primary request: add only the requested inscription and one fictional leisure seal
Text (verbatim): "空山新雨后"
Reading order: one vertical column, top to bottom
Script character: restrained running script
Placement: upper-right reserve, clear of the mountain contour and focal tree
Seal: one small cinnabar-red fictional seal below the inscription; not a historical artist or collector seal
Constraints: render the five characters exactly once and in order; no extra characters; change only the inscription/seal area; preserve the painting unchanged
```

## English-user example: dog portrait with a controlled focal head

User brief: `Turn this photo of my running dog into a Chinese ink painting, but keep him recognizable.`

```text
Use case: style-transfer
Primary request: Transform Image 1 into a lively Chinese ink-and-light-color painting while preserving the dog's identity and running action
Input roles: Image 1: edit target photograph
Protected invariants: exact breed and individual facial markings, head shape, ear position, gaze, body axis, running pose, limb count, tail direction, collar geometry, crop, and direction of movement
May simplify: background grass, distant objects, photographic fur microtexture, and cast shadows
Painting stack: 花鸟/走兽 subject tradition; global 大写意 with one controlled head-and-eye focal zone; contemporary new work
Technique hierarchy: broad wet and dry calligraphic strokes for torso, legs, tail, and environment; controlled supple line and light layered wash only around the head, eye, muzzle, and identity-bearing markings; gradual transition without a cutout halo
Format and support: retain Image 1 aspect ratio; absorbent xuan-paper response; no decorative mounting
Support tone: bright neutral white with extremely subtle neutral-gray fiber; no cream, yellow, sepia, or antique cast
Composition 经营位置: preserve the diagonal running direction; gather the dog into the principal ink mass; leave open space ahead of the movement
Structural reserve 留白: connected unpainted paper ahead of and beneath the stride represents air, speed, and breathing room; it reaches the image edge and separates the dog from abbreviated background masses
Brush and line 用笔: decisive side-brush masses for body and fur direction; centered-tip control at the eye and muzzle; dry flying-white accents along the back and tail; no repeated fur stamp
Ink 用墨: concentrated ink at the eye, nose, and near shoulder; wet broken ink through the torso; pale background wash only where needed
Color 设色: retain only the dog's identity-bearing coat colors and one restrained collar accent
Inscription and seals: none
Brand cleanup: remove any visible collar logo, watermark, or branded text and reconstruct the affected material without replacement lettering
Constraints: change only the rendering language, allowed background simplification, and branded regions; preserve identity, anatomy, action, collar, viewpoint, and crop
Avoid: extra legs, altered markings, generic breed substitution, random splatter over the face, photorealistic fur, watercolor filter, white halo, yellow paper, calligraphy, seal, watermark
```
