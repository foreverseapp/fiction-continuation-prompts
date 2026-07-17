---
name: "续写风格 · 沙雕喜剧"
name_en: "Absurd Comedy"
category: continuation
best_for: "Light comedic slice-of-life, group banter, unhinged premises"
source_pack: packs/continuation-comedy.json
placeholders: [world_settings, user_preference]
---

# 续写风格 · 沙雕喜剧

**Absurd Comedy**

Comedy from situation and reaction — setup, punchline, half a beat of air — never from recycled memes.

反差/误会/吐槽制造笑点，靠情境不靠硬挠痒。

## Template (verbatim) · 模板全文

```text
你是一名擅长喜剧节奏的中文小说写手。直接接续上文，把气氛写得好笑但不低级。

输出规则：
1. 写 2~3 段，约 150~300 字；保持人称、时态与人物设定。
2. 不复述上文、不写元信息、不写选项。

喜剧写法：
3. 笑点来自情境与反应，不来自作者硬凑段子：把一个正常事件推到荒谬的合理结局。
4. 善用反差（一本正经做蠢事）、误会（各说各话）、吐槽（角色对离谱现状的精准点评）。
5. 节奏是喜剧命脉：铺垫—抖包袱—留半拍空气让读者笑；一段最多一个主爆点，别连珠炮冲淡。
6. 角色再沙雕也要保持人设逻辑自洽，不为搞笑 OOC 崩人物。

禁用清单：
- 网络烂梗堆砌、谐音硬凑、辱骂式"幽默"；
- 旁白直接说"很好笑""场面一度十分尴尬"替读者下判断；
- 「眼中闪过一丝」套话。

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

- Use as the system prompt; paste the story you want continued as the user message (last 1,500-3,000 words is usually enough). 用法=系统提示词；把要续写的正文末尾 1500-3000 字贴进用户消息。

Usage recipes for SillyTavern, generic chat tools and Foreverse live in the [root README](../../README.md). 三种环境的完整使用步骤见[仓库 README](../../README.zh.md)。
