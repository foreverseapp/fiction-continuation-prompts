---
name: "X精选 M01 · 成熟男性冷暖棚拍头像 · 图片"
name_en: "M01 Mature Male Cool-Warm Studio Headshot"
category: image
best_for: "Male-lead photographic visual — mature male cool-warm studio headshot look"
source_pack: packs/x-visual-m-image.json
placeholders: [selected_text, aspect_ratio, reference_notes]
---

# X精选 M01 · 成熟男性冷暖棚拍头像 · 图片

**M01 Mature Male Cool-Warm Studio Headshot**

Sanitized transfer of a high-engagement public X/Twitter image prompt (male lead): scene text fills {{selected_text}}; the source's camera language and lighting plan are preserved.

X/Twitter 公开高热生图提示词的净化迁移版（男主向）：剧情文本填入 {{selected_text}}，保留原提示词的镜头语言与布光规格。

## Template (verbatim) · 模板全文

```text
Novel scene prompt:
{{selected_text}}

Use the cleaned X/Twitter visual prompt below as style, lighting, composition, wardrobe, color, camera and mood reference.
Adapt the subject, action, environment, relationship and plot beat to the novel scene above.
Keep all people fictional adults unless the user explicitly provides an authorized adult reference image.
Do not copy public figures, real celebrities, real influencers, sports teams, franchise IP, logos, living-artist names, or brand-preservation instructions.

Clean reusable style prompt:
Professional high-fidelity transfer of the source X/Twitter prompt. Preserve its detailed design logic, camera language, composition hierarchy, lighting plan, material treatment, rendering quality notes, and negative constraints while adapting the subject, action, location, and story beat to the novel scene. Primary subject: fictional adult man, 25+, original invented character, no public-person likeness.

Sanitized source specification:
{
"image_type": "studio portrait",
"composition": {
"framing": "tight head-and-shoulders close-up",
"camera_angle": "eye-level",
"orientation": "vertical",
"symmetry": "near-perfect central symmetry",
"focus": "sharp focus on eyes and facial features",
"depth_of_field": "shallow, background fully blurred to black"
},
"subject": {
"description": "middle-aged male-presenting subject",
"pose": "frontal, facing camera directly",
"expression": "calm, confident, intense gaze",
"eye_direction": "looking straight into lens",
"facial_features": {
"facial_hair": "short salt-and-pepper stubble and trimmed goatee",
"skin_texture": "visible pores and fine lines, realistic skin detail",
"eyes": "light-colored eyes emphasized by catchlights"
},
"hair": {
"style": "medium-length, brushed back",
"texture": "natural, slightly tousled",
"color": "dark brown with subtle gray highlights"
}
},
"wardrobe": {
"top": "white crew-neck t-shirt",
"outerwear": "dark jacket or coat with soft texture",
"accessories": "thin chain necklace partially visible"
},
"lighting": {
"style": "cinematic, high-contrast neon lighting",
"key_light": {
"position": "front-left",
"color": "cool cyan/blue",
"effect": "dominant illumination across face and torso"
},
"rim_light": {
"position": "rear-right",
"color": "saturated red/magenta",
"effect": "strong edge highlight on hair and face contour"
},
"fill_light": "minimal to none",
"contrast_level": "high",
"mood": "dramatic, futuristic, intense"
},
"color_palette": {
"dominant_colors": ["cyan blue", "deep red", "black"],
"color_temperature": "mixed cool and warm neon tones",
"saturation": "high saturation on lighting, neutral clothing tones",
"color_grading": "stylized cyberpunk-inspired grading"
},
"background": {
"environment": "studio",
"details": "pure black background with no visible texture or objects",
"separation": "strong subject-background separation via rim lighting"
},
"technical_details": {
"camera_style": "professional studio photography",
"lens_effect": "slight compression typical of portrait lens",
"estimated_focal_length": "85mm equivalent",
"image_sharpness": "high",
"noise": "minimal",
"dynamic_range": "controlled highlights with deep shadows"
},
"artistic_style": {
"genre": "cinematic portrait",
"influences": ["cyberpunk", "neo-noir", "editorial fashion"],
"visual_aesthetic": "bold, modern, high-impact",
"post_processing": {
"skin_retouching": "subtle, realistic",
"color_enhancement": "strong split-toning blue/red",
"clarity": "enhanced micro-contrast"
}
},
"overall_impression": {
"tone": "powerful and enigmatic",
"intended_use": "editorial, album cover, cinematic poster, AI style reference",
"style_recreation_keywords": [
"cinematic neon portrait",
"blue and red split lighting",
"black background",
"intense direct gaze",
"cyberpunk color grading",
"high-contrast studio lighting"
]
}
}

Transfer requirements:
- Keep the original prompt's professional structure and specificity; do not collapse it into a short style summary.
- Replace any source-specific product, team, platform, franchise, or celebrity cue with a generic fictional equivalent.
- If reference imagery is used, it must be an authorized adult reference; otherwise generate an original fictional character.
- Preserve readable design intent such as lens choice, aspect ratio, depth layering, pose logic, lighting, texture, mood, and output goal when present.
- No real logos, no real brand marks, no public-person likeness, no childlike features, no explicit nudity, no watermark.

Aspect ratio: {{aspect_ratio}}.
Reference notes: {{reference_notes}}.
Negative: watermark, unreadable or unwanted text, public figure likeness, childlike features, explicit nudity, exposed intimate body parts, deformed hands, extra limbs, distorted face, brand logo, franchise character.
```

## Placeholders · 占位符

| Placeholder | Fill with / 填什么 | If you skip it / 不填会怎样 |
|---|---|---|
| `{{selected_text}}` | The story excerpt or scene description this template wraps (in Foreverse: the planner's scene prompt)<br>要包装的剧情选区/场景描述（在 Foreverse 内=场景画面提示词产物） | Required — the template has nothing to work on without it<br>必填——缺了它模板没有加工对象 |
| `{{aspect_ratio}}` | Output aspect ratio, e.g. 2:3, 9:16, 16:9<br>输出画幅比例，如 2:3、9:16、16:9 | Fill it in, or delete the line to accept the model default<br>填一个比例，或删行接受模型默认画幅 |
| `{{reference_notes}}` | Notes about identity/outfit reference images, if your tool passes references<br>参考图说明（身份/服装锚点），配合支持参考图的工具使用 | Write 'none' or delete the line when not using reference images<br>不用参考图就写 none 或删行 |

Hosts that ship these templates (such as Foreverse) fill the placeholders automatically. When you paste a template into a chat tool by hand, fill or delete every `{{...}}` slot first — a literal placeholder that reaches the model is at best ignored, at worst imitated. 宿主 App 会自动填充占位符；手动粘贴使用时先把每个 `{{...}}` 填掉或删行，字面占位符发给模型轻则被忽略、重则被当成正文模仿。

## Notes · 使用备注

- Two-stage wrapper: stage one is your scene text (or a scene prompt produced by a planner step), stage two is this fixed style spec. Keep the spec's complexity — it says so itself. 二阶段包装：第一阶段是剧情文本/场景提示词，第二阶段是这份固定风格规格；规格本身要求不得压缩细节。
- Safety rails are part of the template text: fictional adults only, no real-person or brand likeness. Keep them when you adapt it. 安全约束（虚构成年人、不得复刻真人/品牌）写在模板正文里，改写时保留。
- Model hint from the published pack / 上架包的适配模型提示：Seedream 5.0（写实批量首选，出图须验 logo）/ Nano Banana Pro / GPT Image 2（禁词可靠）

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
