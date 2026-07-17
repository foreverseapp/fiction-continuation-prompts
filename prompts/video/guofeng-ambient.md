---
name: "视频风格 · 古风氛围空镜"
name_en: "Guofeng Ambient Scenery"
category: video
best_for: "Atmospheric guofeng empty-scene clips"
source_pack: packs/video-guofeng-ambient.json
placeholders: [selected_text, duration_seconds, aspect_ratio]
---

# 视频风格 · 古风氛围空镜

**Guofeng Ambient Scenery**

One slow pan over layered ink-wash scenery; one or two drifting elements, nothing transforms.

慢摇 + 山水层次 + 一两样微动元素；水墨低饱和。

## Template (verbatim) · 模板全文

```text
{{selected_text}}

Camera: one slow pan across the scene; no zoom, no second movement. Classical Chinese landscape framing with layered depth — a foreground branch or eave, the subject in the middle ground, distant mist.
Subtle motion only, pick one or two: drifting mist, falling petals or leaves, swaying lanterns, rippling water, incense smoke. Characters absent or nearly still.
Duration: {{duration_seconds}}s. Aspect ratio: {{aspect_ratio}}.
Lighting & mood: soft diffused light, ink-wash inspired muted palette with a single accent color, serene and restrained.
Consistency: no new elements enter the frame; nothing transforms.
Negative: modern objects, flicker, morphing, camera shake, oversaturation, scene cut, unreadable text, watermark, logo.
```

## Placeholders · 占位符

| Placeholder | Fill with / 填什么 | If you skip it / 不填会怎样 |
|---|---|---|
| `{{selected_text}}` | The story excerpt or scene description this template wraps (in Foreverse: the planner's scene prompt)<br>要包装的剧情选区/场景描述（在 Foreverse 内=场景画面提示词产物） | Required — the template has nothing to work on without it<br>必填——缺了它模板没有加工对象 |
| `{{duration_seconds}}` | Clip length in seconds; use a value your video model supports (5-10 is typical)<br>视频时长秒数，按你的视频模型支持档位填（常见 5-10） | Fill it in; a literal {{duration_seconds}} confuses the model<br>必须填数字，留着字面占位符会干扰模型 |
| `{{aspect_ratio}}` | Output aspect ratio, e.g. 2:3, 9:16, 16:9<br>输出画幅比例，如 2:3、9:16、16:9 | Fill it in, or delete the line to accept the model default<br>填一个比例，或删行接受模型默认画幅 |

Hosts that ship these templates (such as Foreverse) fill the placeholders automatically. When you paste a template into a chat tool by hand, fill or delete every `{{...}}` slot first — a literal placeholder that reaches the model is at best ignored, at worst imitated. 宿主 App 会自动填充占位符；手动粘贴使用时先把每个 `{{...}}` 填掉或删行，字面占位符发给模型轻则被忽略、重则被当成正文模仿。

## Notes · 使用备注

- Built around the one-camera-move + one-action-beat pattern that video-model vendors recommend; keep it that way when you edit. 模板按「单运镜 + 单动作拍」公式约束——改写时请保留这两条硬约束。
- Model hint from the published pack / 上架包的适配模型提示：可灵 Kling / 通义万相 Wan / Vidu——空镜微动，国产模型古风语料占优

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
