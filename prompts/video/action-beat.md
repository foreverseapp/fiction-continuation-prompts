---
name: "视频风格 · 单拍动作场面"
name_en: "Single-Beat Action Shot"
category: video
best_for: "One-beat action clips: a sprint, a leap, a swing, a dodge"
source_pack: packs/video-action-beat.json
placeholders: [selected_text, duration_seconds, aspect_ratio]
---

# 视频风格 · 单拍动作场面

**Single-Beat Action Shot**

One tracking shot, exactly one physical beat with a clear start and end pose; no combos, no melee.

一个跟拍 + 一个有起止的动作拍；禁连招禁多人混战。

## Template (verbatim) · 模板全文

```text
{{selected_text}}

Camera: one tracking shot following the subject; keep the subject centered; no second camera movement.
Action: exactly one physical beat completed within {{duration_seconds}} seconds — a sprint, a leap, a swing, a dodge — with a clear start pose and end pose; no combos, no multi-character melee.
Aspect ratio: {{aspect_ratio}}.
Lighting & mood: high-contrast dramatic light; motion blur allowed on fast limbs; dust or debris accents where fitting.
Physics: real gravity and momentum; fabric and hair react to motion naturally.
Consistency: the subject's face and outfit stay stable; background is continuous, nothing teleports.
Negative: extra limbs, warped hands, body distortion, flicker, frame jitter, scene cut, unintended slow motion, unreadable text, watermark, logo.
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
- Model hint from the published pack / 上架包的适配模型提示：可灵 Kling 2.5+ / Veo——动作拍失败率偏高，建议高档位模型

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
