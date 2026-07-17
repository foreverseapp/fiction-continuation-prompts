---
name: "女性向 F01 · 国乙雨夜西装卡面 · 视频"
name_en: "F01 Rainy-Night Suit Card (video)"
category: video
best_for: "Otome-style male-lead motion card — rainy-night suit card look"
source_pack: packs/otome-video.json
placeholders: [selected_text, duration_seconds, aspect_ratio, reference_notes]
---

# 女性向 F01 · 国乙雨夜西装卡面 · 视频

**F01 Rainy-Night Suit Card (video)**

Video variant of the otome visual set: same card look plus one-camera-move and micro-motion constraints; face and hands stay locked.

国乙男主视觉的视频版：同一张卡面风格，附单运镜与微动元素约束，人脸与手保持稳定。

## Template (verbatim) · 模板全文

```text
Novel scene prompt:
{{selected_text}}

Create a short video generation request by adapting the female-oriented otome / anime / 3D animation prompt below to the novel scene.
Preserve the original prompt complexity, character relationship mood, visual tags, lighting plan, materials, camera distance, and negative constraints; do not collapse it into a short style summary.
Use one clear camera movement and one clear subject action. Keep the fictional adult male lead stable across frames.
Avoid public-figure likeness, real idols, franchise IP, logos, living-artist names, brand marks, and childlike features.

Female-oriented reusable visual prompt:
fictional adult man, 25+, original otome game male lead, no public figure likeness. A refined 2D otome game story card illustration: a calm man in a dark tailored suit stands under a transparent umbrella on a rainy city street at night, slightly leaning toward the viewer as if shielding them from rain. Gentle but restrained eye contact, wet black hair strands, elegant hand holding the umbrella handle, rain droplets on suit fabric, blurred neon reflections on pavement, cinematic blue-gray and warm amber contrast, polished anime rendering, delicate facial structure, expressive eyes, well-drawn hands, romantic but non-explicit, vertical 2:3 card composition.
Negative: childlike face, exposed body, oily expression, huge muscles, bad hands, extra fingers, distorted eyes, text, logo, watermark, celebrity resemblance, low-detail background.

Video instructions:
Duration: {{duration_seconds}} seconds.
Aspect ratio: {{aspect_ratio}}.
Camera: choose one movement that matches the prompt, such as slow dolly-in, gentle handheld drift, subtle orbit, first-person push-in, locked-off Live2D portrait hold, or soft parallax card animation.
Motion: keep the face, eyes, and hands stable; animate hair, fabric, rain, snow, lantern light, holograms, steam, petals, reflections, or background bokeh according to the original prompt.
Reference notes: {{reference_notes}}.
Negative: flicker, morphing face, character drift, childlike face, explicit nudity, forced intimacy, public figure likeness, real idol likeness, bad hands, warped fingers, unreadable text, brand logo, franchise character, watermark.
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
- Model hint from the published pack / 上架包的适配模型提示：可灵 Kling / Vidu / 通义万相 Wan / Seedance——Live2D 呼吸感与微动元素

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
