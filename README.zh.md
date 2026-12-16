# fiction-continuation-prompts · AI 续写提示词模板库

对 AI 说「接着写」，它真的会接着写——只是越写越不像你那本书。我们在一本 890 万字的玄幻上做过 20 轮续写实验：裸提示词的链条里，句长波动系数从 0.64 掉到 0.52，文艺腔比喻越堆越密，模型在模仿自己而不是模仿原著（[实验记录](https://foreverse.app/zh/blog/ai-continuation-style-drift)）。这个仓库开源 23 个提示词包、共 162 张模板，用文体化的写法规则加套话禁用清单对抗这种漂移，覆盖续写、剧情分支候选、场景生图和生视频四类场景。

全部模板都已在 [Foreverse](https://foreverse.app) 社区以官方号公开上架，现按 CC BY 4.0 开源。模板是带 `{{占位符}}` 的纯文本，任何能设置 system/user prompt 的写作或聊天工具都能用，并不绑定 Foreverse。

[English README](README.md)

## 为什么「接着写」会跑偏

续写是自回归的。模型写下的每一段都会拼回上下文，成为下一段的参考；写到第二十轮，上下文里可能一半以上是它自己的产物，默认腔调像利息一样复利。表现在数据上就是句子节奏拉平、形容词密度上升、同一个意象反复自我复制，这些在上面链接的实验里都有具体数字。

提示词模板治不了全部。实验记录里也明说：句式节奏的完全对齐，加不加指令都做不到。但把「怎么写」拆成具体规则、把已知的机器套话列成禁用清单，能把漂移速度明显压下来。这套模板做的就是这件事。

## 仓库里有什么

每张模板一个 `.md` 文件（YAML frontmatter + 模板全文 + 占位符说明），在 [`prompts/`](prompts/) 下按类分目录；社区上架时的原始 JSON 逐字节保留在 [`packs/`](packs/)，两处如有出入以 JSON 为准。

### 续写风格 · 11 包 11 张

用作系统提示词，把要续写的正文末尾贴进用户消息。

| 模板 | 什么时候用 |
|---|---|
| [克制文学风 v2](prompts/continuation/literary-v2.md) | 严肃向文字；受不了形容词轰炸和「他很愤怒」式直给的时候 |
| [网文快节奏](prompts/continuation/webnovel-fast.md) | 情节驱动的网文；续写开始注水、原地打转的时候 |
| [细腻情感](prompts/continuation/emotive.md) | 感情线；模型一轮就从暧昧冲到表白的时候 |
| [悬疑张力](prompts/continuation/suspense.md) | 悬疑惊悚；模型憋不住、一口气把真相倒完的时候 |
| [战斗爽感](prompts/continuation/battle-hype.md) | 打斗戏；战斗写成招式名报菜名的时候 |
| [甜宠日常](prompts/continuation/sweet-daily.md) | 低冲突恋爱日常；「甜」老往狗血大误会上滑的时候 |
| [沙雕喜剧](prompts/continuation/comedy.md) | 搞笑向；笑点全靠网络烂梗硬凑的时候 |
| [群像多线](prompts/continuation/ensemble.md) | 多主角、权谋、团队冒险；配角沦为背景板的时候 |
| [古风雅意](prompts/continuation/guofeng.md) | 仙侠古言宫廷；古人嘴里冒现代词的时候 |
| [互动冒险 v2](prompts/continuation/adventure-v2.md) | 互动小说；读者做什么都全然成功、世界毫无反抗的时候 |
| [角色扮演叙事 v2](prompts/continuation/roleplay-v2.md) | RP 式续写；角色说话像写论文、被冒犯还秒道歉的时候 |

### 剧情候选 · 3 包 3 张

这三张产出给读者点选的走向候选（label + outline + tag），读者点选后再由续写模型按小大纲写正文。在宿主 App 之外手动使用时，请自己补一句输出格式要求，比如「以 JSON 数组返回 {label, outline, tags}」——App 导入时会自动追加这份契约。

| 模板 | 什么时候用 |
|---|---|
| [反转导演](prompts/options/twist.md) | 想让每条走向都埋一个有伏笔支撑的反转 |
| [两难抉择](prompts/options/dilemma.md) | 想让每个选择都有代价，没有纯赚不亏的选项 |
| [爽文钩子](prompts/options/webnovel-hook.md) | 想把打脸/逆袭/揭底的爽点直接摆在按钮上 |

### 视频风格 · 4 包 4 张

文生视频包装模板，按「单运镜 + 单动作拍」公式约束（可灵、Veo 的官方提示词指南都收敛到这个形态），并内置闪烁、脸部漂移、多手指等已知失败模式的负面词。

| 模板 | 什么时候用 |
|---|---|
| [人物特写微演技](prompts/video/dialogue-closeup.md) | 人物情绪短片——成功率最高的人物视频形态 |
| [单拍动作场面](prompts/video/action-beat.md) | 一次冲刺/跃起/挥击/闪避，起止姿态清晰 |
| [动漫番剧感](prompts/video/anime-episode.md) | 2D 赛璐璐人物短片，防 3D 化和写实漂移 |
| [古风氛围空镜](prompts/video/guofeng-ambient.md) | 水墨空镜，只让雾、落花这类一两样元素微动 |

### 视觉风格大包 · 5 包 144 张

二阶段包装：剧情文本（或上一步 planner 产出的场景提示词）填进 `{{selected_text}}`，后面跟一份固定的风格规格，统一画风、光影、构图。安全约束（虚构成年人、不得复刻真人与品牌）直接写在模板正文里，复制到别的工具也不会丢。

| 大包 | 张数 | 什么时候用 |
|---|---|---|
| [国乙男主视觉 · 图片](prompts/otome-image/) | 30 | 乙游审美的男主插画：卡面、韩漫、Live2D 立绘、周边 |
| [国乙男主视觉 · 视频](prompts/otome-video/) | 30 | 同一套卡面的视频版，附微动元素约束 |
| [X 精选女主视觉 · 图片](prompts/x-visual-w-image/) | 30 | 写实摄影感（电影人像/棚拍/街拍/杂志风），源自 X/Twitter 公开高热提示词的净化迁移 |
| [X 精选男主视觉 · 图片](prompts/x-visual-m-image/) | 30 | 同系列男主向 |
| [X 精选运镜友好 · 视频](prompts/x-visual-video/) | 24 | X 系列里最扛得住视频生成的子集，钉死单运镜 |

逐张出处保留在 [`packs/`](packs/) 的包 JSON 里：X 系列每张模板的 `sourceLabel` / `sourceUrl` 字段记录原发帖账号与推文链接；国乙系列的 source 字段是内部策展图库编号，不指向公开网页。

## 在任何工具里怎么用

以通用聊天工具（ChatGPT / Claude / DeepSeek / 本地模型）为例：

1. 打开模板文件，复制围栏代码块里的全文。
2. 把每个 `{{...}}` 填掉或删行。`{{world_settings}}` 放你的设定集/世界书文本，`{{user_preference}}` 放长期口味；没有就删。字面占位符发给模型，轻则被忽略，重则被当成正文模仿。
3. 填好的模板设为系统提示词（工具没有 system 位就作为第一条消息）。
4. 把正文末尾 1500~3000 字贴进用户消息，发送。生图/生视频模板则把场景片段填进 `{{selected_text}}`，整段发给图像/视频模型。

SillyTavern 用户注意一件事：酒馆自己也用 `{{宏}}` 语法（`{{char}}`、`{{user}}`），但 `{{world_settings}}` 这些不是酒馆宏，酒馆不会替你展开，粘贴前必须先替换成真实文本。填好后放进系统提示词位，或以 system 角色注入 depth 0 的作者注释；`{{world_settings}}` 对应你平时放世界书的材料，`{{user_preference}}` 对应你的常驻回复要求。

在 Foreverse 里则是一键路径：社区页搜包名（如「续写风格 · 克制文学风」「国乙男主视觉」），导入即可。App 会在请求时自动填充全部占位符——世界设定取自书内材料，`{{selected_text}}` 取自你的选区，画幅和时长取自召唤表单。

## 模板的设计取向

以下几条都能在模板正文里直接看到：

- 指令层与材料层分开。写法规则编号排在上方，材料槽（`{{world_settings}}`、`{{user_preference}}`）带标签钉在末尾，模型不用猜哪句是规则、哪句是参考材料。视觉大包是镜像形态：剧情文本在前，固定风格规格在后。
- 禁用清单优于「写得生动些」。每个续写包收尾都有一小段禁用清单，点名机器味中文的具体套话——「眼中闪过一丝」、「不是A而是B」对仗、旁白替读者判断「很好笑」。正向的氛围词只会产出新的套话，禁具体字符串才可校验。
- 输出有硬边界。字数、段数、「不复述上文、不写元信息、不写选项」在每张续写模板里都有，因为续写质量崩坏最先从越写越长开始。
- 文体规律写成具体规则。悬疑=每次最多揭一层新信息且必须带出新疑问；战斗=力量有代价、一段至少一次攻守易势；感情=每次只推进半步。每种风格编码 3~5 条这样的规则，取代「写得悬疑些」这类形容词指令。
- 视频钉死「单运镜 + 单动作」。一个镜头运动、恰好一个有起止姿态的动作，负面词盯防闪烁与肢体畸变。
- 安全约束随文本走。视觉模板的约束（虚构成年人、不碰真人与品牌）写在 prompt 正文里，复制到哪都在。

## 常见问题

**模板是中文还是英文？** 14 张续写/候选模板是中文写法指令（面向中文网文，按许可证可自由翻译改编）；4 张视频模板和 144 张视觉大包模板是英文，因为图像/视频模型对英文解析最稳。

**可以改吗？** 可以，CC BY 4.0 允许署名改编。两个设计上的请求：改续写包时保留禁用清单（那是反漂移的核心载荷）；改视觉包时保留安全约束文本。

**为什么有的叫 v2？** 那几张经历过一轮公开修订：初版实测偏弱，v2 补进了情绪外化纪律和 AI 味禁用清单。

**必须用 Foreverse 吗？** 不必须。模板就是纯文本，Foreverse 只是一键导入的那条路。

## 目录结构

```
prompts/    每模板一个 .md：frontmatter + 逐字模板全文 + 占位符说明
packs/      23 个原始包 JSON，与社区上架版逐字节一致
LICENSE     CC BY 4.0
```

## 在线浏览与 Foreverse 客户端

- **在线提示词库与模板**：[foreverse.cn/zh/prompts](https://foreverse.cn/zh/prompts) · [免费浏览器工具 `/zh/labs`](https://foreverse.cn/zh/labs)
- **Foreverse 官方产品主页（Android & iOS）**：[foreverse-app/foreverse](https://github.com/foreverse-app/foreverse) · [官网安卓直装](https://foreverse.cn/download) · [App Store 海外区](https://apps.apple.com/app/id6791037004)
- **配套开源仓库**：[`character-card-skills`](https://github.com/foreverse-app/character-card-skills) · [`character-card-tools`](https://github.com/foreverse-app/character-card-tools) · [`zh-ai-flavor-rules`](https://github.com/foreverseapp/zh-ai-flavor-rules)

## 许可证与署名

[CC BY 4.0](LICENSE)，© 2026 [Foreverse](https://foreverse.app)。自由使用、改编、再分发，署名「Foreverse」并附 [foreverse.app](https://foreverse.app) 链接即可。`prompts/` 里的模板文本与上架包逐字一致；文档与 `packs/` JSON 若有出入，以 JSON 为准。
