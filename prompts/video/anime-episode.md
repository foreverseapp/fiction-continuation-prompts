---
name: "视频风格 · 动漫番剧感"
name_en: "Anime Episode Look"
category: video
best_for: "2D anime-style character clips"
source_pack: packs/video-anime-episode.json
placeholders: [selected_text, duration_seconds, aspect_ratio]
---

# 视频风格 · 动漫番剧感

**Anime Episode Look**

Cel shading and clean line art with a single gentle push-in; negatives guard against 3D/realism drift.

2D 番剧观感：赛璐璐 + 缓推单运镜 + 防写实漂移。

## Template (verbatim) · 模板全文

```text
{{selected_text}}

Camera: one gentle push-in toward the subject; no other movement.
Style: 2D anime episode look — clean line art, cel shading, expressive eyes with highlight dots, wind-blown hair strands; speed lines or soft bokeh background accents where fitting.
Action: one clear subject action or emotional beat completed within {{duration_seconds}} seconds.
Aspect ratio: {{aspect_ratio}}.
Lighting & mood: bright key light with soft bloom, saturated but coherent palette.
Consistency: character design stays on-model across all frames; no style drift toward realism.
Negative: 3D render look, photorealistic skin, face drift, extra fingers, flicker, scene cut, unreadable text, watermark, logo.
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
- Model hint from the published pack / 上架包的适配模型提示：Vidu / 可灵 Kling / Veo——防 3D 化/写实漂移负面词已内置

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
