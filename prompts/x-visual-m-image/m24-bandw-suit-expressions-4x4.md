---
name: "X精选 M24 · 黑白西装表情 4x4 · 图片"
name_en: "M24 B&W Suit Expressions 4x4"
category: image
best_for: "Male-lead photographic visual — b&w suit expressions 4x4 look"
source_pack: packs/x-visual-m-image.json
placeholders: [selected_text, aspect_ratio, reference_notes]
---

# X精选 M24 · 黑白西装表情 4x4 · 图片

**M24 B&W Suit Expressions 4x4**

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
 "generation_request": {
 "meta_data": {
 "task_type": "bw_male_expression_grid_appearance_transfer",
 "language": "en",
 "priority": "highest",
 "version": "v1.0_BW_MALE_GRID_KEEP_POSES_APPEARANCE_GUIDE"
 },
 "input": {
 "mode": "image_to_image",
 "reference_guidance": "optional authorized adult reference for broad appearance guidance only",
 "preserve_visual_continuity": true,
 "preserve_general_facial_proportions": true,
 "preserve_hairstyle": true,
 "notes": "PRIMARY STRUCTURE ANCHOR: use the uploaded male 4x4 grid image (suit photobooth). Keep the exact 4x4 layout, crop, spacing, poses, gestures, hand placements, and framing in every panel. PRIMARY APPEARANCE ANCHOR: use the authorized adult reference photo as a broad character-appearance guide. Replace the man in all panels with a fictional adult character while preserving pose rhythm and expression intensity. Keep suit-and-tie styling and clean studio background. Maintain visual continuity across all 16 panels."
 },
 "output": {
 "aspect_ratio": "1:1",
 "resolution": "ultra_high",
 "num_images": 1,
 "layout": {
 "type": "grid",
 "rows": 4,
 "cols": 4,
 "gutter": "thin",
 "panel_consistency": "high"
 },
 "sharpness": "crisp_studio",
 "grain": "subtle_analog_bw"
 },
 "scene": {
 "environment": "clean white studio backdrop",
 "lighting": {
 "style": "high-key studio",
 "key_light": "front softbox",
 "fill": "balanced fill",
 "avoid": "dramatic cinematic shadows"
 },
 "camera": {
 "lens": "50mm",
 "framing": "mid chest to head (varies per panel but keep same as structure image)",
 "focus": "eyes sharp"
 }
 },
 "subject": {
 "type": "adult man",
 "wardrobe": "black suit, white shirt, black tie (match structure image), no logos",
 "grooming": "match reference hairstyle as closely as possible while keeping overall look consistent",
 "anatomy_rules": "realistic hands, correct fingers, no distortions"
 },
 "style": {
 "color": "pure black and white",
 "contrast": "medium_high",
 "background": "keep identical to structure image",
 "finish": "clean studio print look"
 },
 "quality_control": {
 "appearance_continuity": "high, authorized reference only",
 "hands_priority": "high",
 "avoid": [
 "extra fingers",
 "missing fingers",
 "deformed hands",
 "warped face",
 "uneven eyes",
 "melted mouth",
 "appearance drift across panels",
 "text",
 "watermark",
 "logo"
 ]
 },
 "negative_prompt": [
 "color",
 "sepia",
 "cinematic lighting",
 "blur",
 "low resolution",
 "distorted anatomy",
 "plastic skin",
 "face mismatch"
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
