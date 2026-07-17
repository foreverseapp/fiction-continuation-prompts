---
name: "X精选 M09 · 白色机能服低角度肖像 · 图片"
name_en: "M09 White Techwear Low-Angle Portrait"
category: image
best_for: "Male-lead photographic visual — white techwear low-angle portrait look"
source_pack: packs/x-visual-m-image.json
placeholders: [selected_text, aspect_ratio, reference_notes]
---

# X精选 M09 · 白色机能服低角度肖像 · 图片

**M09 White Techwear Low-Angle Portrait**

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
Create an ultra-photorealistic cinematic portrait of a man viewed from a slightly low angle looking upward with a confident, powerful expression. Generate his face using the uploaded portrait photo. The composition is a tight upper-body portrait with the head tilted slightly upward, emphasizing the jawline and beard structure.
The background is a smooth vibrant studio
gradient transitioning between deep orange and warm red tones, creating a
dramatic modern aesthetic. Use strong cinematic dual-color lighting: warm
red/orange light from one side and cool teal/blue rim lighting from the
opposite side to create striking contrast across the face and beard. The man
is wearing a futuristic white oversized puffer jacket with large quilted sections
and a high protective collar. The jacket should look premium and modern with
realistic fabric folds, padded insulation volume, and subtle material sheen
similar to high-end technical winter fashion. Add extremely detailed textures:
visible skin pores, beard hair strands, subtle facial imperfections, realistic lip
texture, micro skin reflections, and detailed hair follicles. The sunglasses
should have thin metal frames with realistic reflections and slightly tinted
lenses reflecting the colored lighting. The white puffer jacket must show
detailed stitching, fabric grain, padded segments, and realistic light interaction
across the material. Lighting should create soft shadows, strong color
contrast, and dramatic highlights across the face, beard, glasses, and jacket.
Maintain sharp focus on the subject with studio-quality depth and clarity.
Ultra photorealistic portrait photography, cinematic studio lighting, hyper-
detailed textures, 8K detail, premium editorial fashion portrait, extremely
realistic skin and fabric materials.
Add a subtle handwritten text in the bottom-right corner that reads "No creator signature or watermark text", elegant fashion-editorial signature style, thin white ink, slightly transparent, like a photographer's signature on a luxury magazine shoot.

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
