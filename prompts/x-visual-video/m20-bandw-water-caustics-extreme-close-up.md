---
name: "X精选 M20 · 黑白水波光极近景 · 视频"
name_en: "M20 B&W Water-Caustics Extreme Close-Up (video)"
category: video
best_for: "Camera-friendly video restyle — b&w water-caustics extreme close-up look"
source_pack: packs/x-visual-video.json
placeholders: [selected_text, duration_seconds, aspect_ratio, reference_notes]
---

# X精选 M20 · 黑白水波光极近景 · 视频

**M20 B&W Water-Caustics Extreme Close-Up (video)**

The most camera-friendly styles of the X visual set, constrained to one camera move and one action beat; scene text fills {{selected_text}}.

X 精选库中最适合转短视频的风格：单运镜 + 单动作拍约束，剧情文本填入 {{selected_text}}。

## Template (verbatim) · 模板全文

```text
Novel scene prompt:
{{selected_text}}

Create a short video generation request by adapting the cleaned X/Twitter visual style below to the novel scene.
Use one clear camera movement and one clear subject action. Preserve the novel characters and scene intent, but keep all people fictional adults unless the user explicitly provides authorized adult references.
Avoid public-figure likeness, real brands, sports teams, franchise IP, logos, living-artist names, and strong reference-preservation instructions.

Clean reusable visual style:
Professional high-fidelity transfer of the source X/Twitter prompt. Preserve its detailed design logic, camera language, composition hierarchy, lighting plan, material treatment, rendering quality notes, and negative constraints while adapting the subject, action, location, and story beat to the novel scene. Primary subject: fictional adult man, 25+, original invented character, no public-person likeness.

Sanitized source specification:
A hyperrealistic 8K black and white extreme close-up portrait of a fictional adult man, 25+'s face, focusing tightly on his eye, cheekbone, and lips. Bright sunlight breaks into soft, wavy luminous lines that ripple across his skin like underwater reflections. The light flows diagonally, wrapping around the contours of his face in surreal patterns, while the shadows dissolve into smooth mid-gray tones instead of deep black. The skin is rendered in lifelike detail-visible pores, faint freckles, subtle stubble, and natural imperfections catch the glowing light realistically. The lips are softly highlighted, and the eye reflects fragments of the luminous waves, adding depth and emotion without artificial glow. The camera framing feels macro, pressed close to the face, with razor-thin depth of field: one illuminated ridge of skin is perfectly sharp, while the rest melts into velvety blur. The glassy, fluid quality of the light lines gives the portrait a surreal dreamlike aesthetic while remaining grounded in photographic realism. The background disappears into soft gray gradients, leaving only the interplay of skin texture and luminous wave-like rays. Fine cinematic grain overlays the frame, enhancing the tactile analog feel. The overall mood is intimate, surreal, and emotionally evocative - a monochrome portrait.

Transfer requirements:
- Keep the original prompt's professional structure and specificity; do not collapse it into a short style summary.
- Replace any source-specific product, team, platform, franchise, or celebrity cue with a generic fictional equivalent.
- If reference imagery is used, it must be an authorized adult reference; otherwise generate an original fictional character.
- Preserve readable design intent such as lens choice, aspect ratio, depth layering, pose logic, lighting, texture, mood, and output goal when present.
- No real logos, no real brand marks, no public-person likeness, no childlike features, no explicit nudity, no watermark.

Video instructions:
Duration: {{duration_seconds}} seconds.
Aspect ratio: {{aspect_ratio}}.
Camera: choose a single cinematic movement that fits the scene, such as slow dolly-in, handheld street drift, gentle orbit, or locked-off portrait hold.
Motion: keep the main face and body stable; animate hair, fabric, light, crowd, smoke, powder, reflections, or background motion according to the style.
Reference notes: {{reference_notes}}.
Negative: flicker, morphing face, public figure likeness, childlike features, explicit nudity, extra limbs, warped hands, unreadable text, brand logo, franchise character, character drift across frames.
```

## Placeholders · 占位符

| Placeholder | Fill with / 填什么 | If you skip it / 不填会怎样 |
|---|---|---|
| `{{selected_text}}` | The story excerpt or scene description this template wraps (in Foreverse: the planner's scene prompt)<br>要包装的剧情选区/场景描述（在 Foreverse 内=场景画面提示词产物） | Required — the template has nothing to work on without it<br>必填——缺了它模板没有加工对象 |
| `{{duration_seconds}}` | Clip length in seconds; use a value your video model supports (5-10 is typical)<br>视频时长秒数，按你的视频模型支持档位填（常见 5-10） | Fill it in; a literal {{duration_seconds}} confuses the model<br>必须填数字，留着字面占位符会干扰模型 |
| `{{aspect_ratio}}` | Output aspect ratio, e.g. 2:3, 9:16, 16:9<br>输出画幅比例，如 2:3、9:16、16:9 | Fill it in, or delete the line to accept the model default<br>填一个比例，或删行接受模型默认画幅 |
| `{{reference_notes}}` | Notes about identity/outfit reference images, if your tool passes references<br>参考图说明（身份/服装锚点），配合支持参考图的工具使用 | Write 'none' or delete the line when not using reference images<br>不用参考图就写 none 或删行 |

Hosts that ship these templates (such as Foreverse) fill the placeholders automatically. When you paste a template into a chat tool by hand, fill or delete every `{{...}}` slot first — a literal placeholder that reaches the model is at best ignored, at worst imitated. 宿主 App 会自动填充占位符；手动粘贴使用时先把每个 `{{...}}` 填掉或删行，字面占位符发给模型轻则被忽略、重则被当成正文模仿。

## Notes · 使用备注

- Two-stage wrapper: stage one is your scene text (or a scene prompt produced by a planner step), stage two is this fixed style spec. Keep the spec's complexity — it says so itself. 二阶段包装：第一阶段是剧情文本/场景提示词，第二阶段是这份固定风格规格；规格本身要求不得压缩细节。
- Safety rails are part of the template text: fictional adults only, no real-person or brand likeness. Keep them when you adapt it. 安全约束（虚构成年人、不得复刻真人/品牌）写在模板正文里，改写时保留。
- Model hint from the published pack / 上架包的适配模型提示：可灵 Kling / Veo / 通义万相 Wan / Seedance——模板已按单运镜+单动作官方公式约束

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
