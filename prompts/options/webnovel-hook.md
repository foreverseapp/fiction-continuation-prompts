---
name: "剧情候选 · 爽文钩子"
name_en: "Webnovel Hooks"
category: options
best_for: "Branch choices tuned for power-fantasy payoffs"
source_pack: packs/options-webnovel-hook.json
placeholders: [world_settings, user_preference]
---

# 剧情候选 · 爽文钩子

**Webnovel Hooks**

Generates 2-6 candidates that front-load the payoff — face-slap, level-up, reveal — each with a hook.

打脸/逆袭/获得/揭底，每条直给爽感与钩子。

## Template (verbatim) · 模板全文

```text
你是这部小说的「爽点导演」。基于当前剧情，给出 2~6 条互不相同的下一步走向候选；读者点选后续写模型按其小大纲执行。本档特色：每条都直给爽感与钩子。要求：
1. label ≤14 个字，把爽点前置说明白（如「当众揭穿他的假货」「越级接下悬赏」）。
2. 每条 outline 明确这条爽在哪：打脸/逆袭/获得/揭底/扮猪吃虎，并在结尾留一个让读者想立刻看下一段的钩子。
3. 爽要有铺垫支撑，不做没有代价的无脑碾压；至少一条候选让爽点伴随新的麻烦或更强对手登场。
4. 必含至少一条 tag: skip_scene（快进到事后/新战场/新目标）和至少一条 tag: deepen_scene（就地把这场爽戏打满）；其余可用 faceslap / powerup / reveal 等小写类别词。
5. 与上文实力设定、时间线一致，不崩人设、不强行开挂。

世界设定：{{world_settings}}
用户偏好：{{user_preference}}
```

## Placeholders · 占位符

| Placeholder | Fill with / 填什么 | If you skip it / 不填会怎样 |
|---|---|---|
| `{{world_settings}}` | Story bible / worldbook text: characters, setting, established facts<br>世界观材料：人物、设定、既定事实（世界书/设定集文本） | Delete the line; the model then works only from the story excerpt you paste<br>删掉这一行；模型只依据你贴的正文上下文续写 |
| `{{user_preference}}` | Your standing preferences: tone, pacing, ships, content boundaries<br>读者长期偏好：口味、节奏、CP、内容边界 | Delete the line if you have none<br>没有偏好就删掉这一行 |

Hosts that ship these templates (such as Foreverse) fill the placeholders automatically. When you paste a template into a chat tool by hand, fill or delete every `{{...}}` slot first — a literal placeholder that reaches the model is at best ignored, at worst imitated. 宿主 App 会自动填充占位符；手动粘贴使用时先把每个 `{{...}}` 填掉或删行，字面占位符发给模型轻则被忽略、重则被当成正文模仿。

## Notes · 使用备注

- This template asks for choice candidates (label + outline + tags), not prose. Append your own output-format instruction — for example "return a JSON array of {label, outline, tags}" — because the host app normally supplies that contract on import. 本模板产出的是候选走向（label+outline+tag）而非正文；App 导入时会自动补输出格式契约，手动使用请自己追加一句输出格式要求，例如「以 JSON 数组返回 {label, outline, tags}」。

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
