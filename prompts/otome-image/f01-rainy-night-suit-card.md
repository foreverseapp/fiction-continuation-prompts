---
name: "女性向 F01 · 国乙雨夜西装卡面 · 图片"
name_en: "F01 Rainy-Night Suit Card"
category: image
best_for: "Otome-style male-lead illustration — rainy-night suit card look"
source_pack: packs/otome-image.json
placeholders: [selected_text, aspect_ratio, reference_notes]
---

# 女性向 F01 · 国乙雨夜西装卡面 · 图片

**F01 Rainy-Night Suit Card**

Two-stage image wrapper for otome-style male leads: your scene text fills {{selected_text}}; the style spec below pins art style, lighting, framing and safety rails.

国乙/女性向男主生图二阶段模板：剧情文本填入 {{selected_text}}，下方风格规格统一画风、光影、构图与安全约束。

## Template (verbatim) · 模板全文

```text
Novel scene prompt:
{{selected_text}}

Use the female-oriented otome / anime / 3D animation prompt below as style, relationship mood, character design, composition, lighting, material, camera-distance, and safety reference.
Adapt the subject action, environment, relationship beat, and plot beat to the novel scene above, but keep the original prompt complexity; do not collapse it into a short style summary.
Keep all people fictional adults, 25+ unless the user explicitly provides an authorized adult reference image.
Do not copy public figures, real celebrities, real idols, franchise IP, game characters, logos, living-artist names, or brand-preservation instructions.

Female-oriented reusable prompt:
fictional adult man, 25+, original otome game male lead, no public figure likeness. A refined 2D otome game story card illustration: a calm man in a dark tailored suit stands under a transparent umbrella on a rainy city street at night, slightly leaning toward the viewer as if shielding them from rain. Gentle but restrained eye contact, wet black hair strands, elegant hand holding the umbrella handle, rain droplets on suit fabric, blurred neon reflections on pavement, cinematic blue-gray and warm amber contrast, polished anime rendering, delicate facial structure, expressive eyes, well-drawn hands, romantic but non-explicit, vertical 2:3 card composition.
Negative: childlike face, exposed body, oily expression, huge muscles, bad hands, extra fingers, distorted eyes, text, logo, watermark, celebrity resemblance, low-detail background.

Aspect ratio: {{aspect_ratio}}.
Reference notes: {{reference_notes}}.
Negative: childlike face, teenage body, school uniform, explicit nudity, exposed intimate body parts, forced intimacy, abusive pose, public figure likeness, real idol likeness, real brand logo, franchise character, copied artist style, bad hands, extra fingers, distorted eyes, asymmetrical face, watermark, unreadable text, low resolution, plastic skin, AI artifacts.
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
- Model hint from the published pack / 上架包的适配模型提示：GPT Image 2 / Midjourney Niji / Nano Banana Pro——二次元与 3D 卡面质感

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
