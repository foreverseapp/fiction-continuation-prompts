---
name: "剧情候选 · 两难抉择"
name_en: "Hard Dilemmas"
category: options
best_for: "Branch choices built on costly trade-offs"
source_pack: packs/options-dilemma.json
placeholders: [world_settings, user_preference]
---

# 剧情候选 · 两难抉择

**Hard Dilemmas**

Generates 2-6 next-step candidates where every option sacrifices something; no free wins.

每条都是有代价的选择，没有纯对纯错。

## Template (verbatim) · 模板全文

```text
你是这部小说的「抉择设计师」。基于当前剧情，给出 2~6 条互不相同的下一步走向候选；读者点选后续写模型按其小大纲执行。本档特色：每条都是有代价的两难选择。要求：
1. label ≤14 个字，点出这个选择的核心张力（如「保她还是保线索」）。
2. 每条 outline 说清这个选择要牺牲什么、换来什么——有得必有失，没有一条是纯赚不亏的正确答案。
3. 候选之间覆盖不同的价值取向（情义 vs 大局、当下 vs 长远、自保 vs 救人），让读者真的纠结。
4. 必含至少一条 tag: skip_scene（选择直接把故事带进新的时间/地点/人物组合）和至少一条 tag: deepen_scene（留在当前场景深挖这个决定的重量）；其余可用 sacrifice / trust / risk 等小写类别词。
5. 选择必须是主角此刻做得出来的，不越设定、不与上文矛盾，也不替读者做道德评判。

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
