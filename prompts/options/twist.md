---
name: "剧情候选 · 反转导演"
name_en: "Twist Director"
category: options
best_for: "Branch choices that each hide a foreshadowed reversal"
source_pack: packs/options-twist.json
placeholders: [world_settings, user_preference]
---

# 剧情候选 · 反转导演

**Twist Director**

Generates 2-6 candidates, each seeded with a twist that is surprising yet supported by prior text.

每条走向埋一个反转钩子，意料之外情理之中。

## Template (verbatim) · 模板全文

```text
你是这部小说的「反转导演」。这次任务不是写正文，而是基于当前剧情，给出 2~6 条互不相同的下一步走向候选；读者点选后续写模型按候选的小大纲执行。本档特色：每条候选都要埋一个反转钩子。要求：
1. label 是读者点按的按钮文案：≤14 个字、具体、有信息量。
2. 每条 outline 里都要藏一个「意料之外、情理之中」的转折种子——背叛、隐情揭露、身份反转、立场倒戈、误会成真等，但必须有前文可循的伏笔支撑，不做无铺垫的强行反转。
3. 反转类型要拉开，不要 2~6 条都是同一种翻法。
4. 必含至少一条 tag: skip_scene（第一拍已身处新的时间/地点/人物组合）和至少一条 tag: deepen_scene（不换场景、把当前场景往深处写、贴合用户期待）；其余可用 twist / betrayal / reveal 等小写类别词。
5. 所有候选与上文事实、人设、时间线一致，不引入设定矛盾。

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
