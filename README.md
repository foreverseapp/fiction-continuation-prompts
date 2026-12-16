# fiction-continuation-prompts

**23 prompt packs (162 templates) for AI fiction continuation, branch choices, and scene-to-image/video generation.** Bare "continue the story" prompts drift: in a 20-round test on an 8.9-million-character xianxia novel, sentence-length variation collapsed from 0.64 to 0.52 and the model's stock metaphors multiplied — it slowly imitates itself instead of the book ([experiment write-up, zh](https://foreverse.app/zh/blog/ai-continuation-style-drift)). These templates counter that with genre-specific craft rules, ban lists for machine-flavored phrases, and explicit placeholder slots for your story material.

Everything here shipped as official template packs in the [Foreverse](https://foreverse.app) community and is now open-sourced under CC BY 4.0. The templates are plain text with `{{placeholder}}` slots — they work in any tool that lets you set a system or user prompt, not just in Foreverse.

[中文版 README](README.zh.md)

## Why a bare "continue" prompt goes wrong

Continuation is autoregressive: every paragraph the model writes gets fed back as context for the next one. By round twenty, more than half of the "reference text" can be the model's own output, so its default voice compounds. The failure shows up in measurable ways — sentence rhythm flattens, adjective density climbs, one pet image gets recycled until it hurts. Related English write-ups from the same experiment series: [three ways LLMs fail at long fiction](https://foreverse.app/blog/three-ways-llms-fail-long-fiction) and [which model clones your novel's style](https://foreverse.app/blog/which-model-clones-your-novel-style).

A style template cannot fix everything (no prompt fully restores a book's sentence rhythm — the write-ups are honest about that), but pinning concrete rules and banning the known tics measurably slows the drift. That is what this collection is for.

## What's inside

Every template's full text, placeholder docs, and usage notes live in [`prompts/`](prompts/); the original pack JSON (as published in the Foreverse community) is preserved byte-for-byte in [`packs/`](packs/). Pack titles are Chinese as published; the FAQ below covers which template bodies are Chinese and which are English.

### Continuation styles — 11 packs, 11 templates

Use as a system prompt; paste the tail of your story as the user message.

| Template | When to use it |
|---|---|
| [Restrained Literary v2](prompts/continuation/literary-v2.md) 克制文学风 | Literary prose; when output drowns in adjectives and named emotions |
| [Webnovel Fast Pace](prompts/continuation/webnovel-fast.md) 网文快节奏 | Plot-driven webnovels; when continuations stall and pad word count |
| [Nuanced Emotion](prompts/continuation/emotive.md) 细腻情感 | Romance arcs; when the model sprints from tension to confession in one pass |
| [Suspense Tension](prompts/continuation/suspense.md) 悬疑张力 | Horror and mystery; when the model dumps the whole truth at once |
| [Battle Hype](prompts/continuation/battle-hype.md) 战斗爽感 | Fight scenes; when combat reads like a list of move names |
| [Sweet Daily Fluff](prompts/continuation/sweet-daily.md) 甜宠日常 | Low-conflict romance; when "sweet" keeps escalating into melodrama |
| [Absurd Comedy](prompts/continuation/comedy.md) 沙雕喜剧 | Comedic scenes; when jokes come from recycled memes instead of the situation |
| [Ensemble Multi-Thread](prompts/continuation/ensemble.md) 群像多线 | Multi-POV casts; when side characters turn into wallpaper |
| [Classical Guofeng Elegance](prompts/continuation/guofeng.md) 古风雅意 | Xianxia, palace, wuxia; when modern slang leaks into period dialogue |
| [Interactive Adventure v2](prompts/continuation/adventure-v2.md) 互动冒险 v2 | Interactive fiction; when reader actions succeed without cost |
| [Roleplay Narration v2](prompts/continuation/roleplay-v2.md) 角色扮演叙事 v2 | RP-style continuation; when characters speak in essays and forgive instantly |

### Branch choice generators — 3 packs, 3 templates

These produce candidate directions (label + outline + tags) for the reader to pick, not prose. Outside a host app, append your own output-format line (e.g. "return a JSON array of `{label, outline, tags}`").

| Template | When to use it |
|---|---|
| [Twist Director](prompts/options/twist.md) 反转导演 | Each candidate hides a reversal that prior text can support |
| [Hard Dilemmas](prompts/options/dilemma.md) 两难抉择 | Every option costs something; no free wins |
| [Webnovel Hooks](prompts/options/webnovel-hook.md) 爽文钩子 | Power-fantasy payoffs front-loaded, each with a next-chapter hook |

### Video shot templates — 4 packs, 4 templates

Text-to-video wrappers built on the one-camera-move + one-action-beat pattern that Kling and Veo prompt guides recommend, with negative terms for the known failure modes (flicker, face drift, extra fingers).

| Template | When to use it |
|---|---|
| [Close-Up Micro-Acting](prompts/video/dialogue-closeup.md) 人物特写微演技 | Character emotion clips — the highest-success-rate video form |
| [Single-Beat Action Shot](prompts/video/action-beat.md) 单拍动作场面 | One sprint / leap / swing / dodge with clear start and end poses |
| [Anime Episode Look](prompts/video/anime-episode.md) 动漫番剧感 | 2D cel-shaded character clips; guards against 3D/realism drift |
| [Guofeng Ambient Scenery](prompts/video/guofeng-ambient.md) 古风氛围空镜 | Ink-wash ambient scenery with one or two drifting elements |

### Visual style bundles — 5 packs, 144 templates

Two-stage wrappers: your scene text (or a planner-produced scene prompt) fills `{{selected_text}}`, and a fixed style spec pins art style, lighting, composition, and safety rails. Safety text — fictional adults only, no real-person or brand likeness — is part of every template.

| Bundle | Templates | When to use it |
|---|---|---|
| [Otome male-lead images](prompts/otome-image/) 国乙男主视觉·图片 | 30 | Otome-game-style illustration: story cards, manhwa leads, Live2D standees, merch |
| [Otome male-lead videos](prompts/otome-video/) 国乙男主视觉·视频 | 30 | Video variants of the same 30 looks, with micro-motion constraints |
| [Female-lead photo styles](prompts/x-visual-w-image/) X 精选女主视觉 | 30 | Photographic looks (cinematic portrait, studio, street, editorial) transferred from sanitized high-engagement public X/Twitter prompts |
| [Male-lead photo styles](prompts/x-visual-m-image/) X 精选男主视觉 | 30 | Same series, male leads |
| [Camera-friendly video restyles](prompts/x-visual-video/) X 精选视频 | 24 | The subset of the X series that survives video generation, constrained to one camera move |

Per-template source attribution lives in the pack JSON in [`packs/`](packs/): every X-series template records the original poster handle and tweet URL in its `sourceLabel` / `sourceUrl` fields; the otome bundles' source fields are internal curation-gallery indexes, not public URLs.

## How to use them in any tool

The templates are tool-agnostic. Two worked recipes:

**Generic chat (ChatGPT, Claude, DeepSeek, a local model):**

1. Open a template file, copy the text from the fenced block.
2. Fill or delete every `{{...}}` slot — `{{world_settings}}` takes your story bible, `{{user_preference}}` your standing tastes; delete lines you have nothing for. A literal placeholder that reaches the model is at best ignored, at worst imitated.
3. Set the result as the system prompt (or the first message if your tool has no system slot).
4. Paste the last 1,500–3,000 words of your story as the user message and send. For the image/video wrappers, paste the scene passage into `{{selected_text}}` instead and send the whole thing to your image/video model.

**SillyTavern:**

Paste the filled template into your system prompt slot, or into an Author's Note injected at depth 0 with the system role. One caution: SillyTavern has its own `{{macro}}` syntax (`{{char}}`, `{{user}}`, ...). Our slots like `{{world_settings}}` are not ST macros, so replace them with real text *before* pasting — ST will not expand them for you. `{{world_settings}}` maps naturally to what you'd keep in World Info; `{{user_preference}}` to your usual response directives.

## In Foreverse: one-tap import

Inside [Foreverse](https://foreverse.app) these packs are already published on the official account. Open the community tab, search the pack title (e.g. 「续写风格 · 克制文学风」 or 「国乙男主视觉」), and import — the app then fills every placeholder automatically at request time: world settings from the book's own material, `{{selected_text}}` from your selection, aspect ratio and duration from the request form.

## How these templates are built

Six principles, all visible in the template text itself:

1. Instruction layer and material layer stay separate. Craft rules sit at the top as numbered lines; material slots (`{{world_settings}}`, `{{user_preference}}`) sit at the bottom, labeled. The model never has to guess which text is a rule and which is reference. The visual bundles keep the same discipline in mirror form — scene text first, fixed style spec after.
2. Ban lists beat "write vividly". Each continuation pack ends with a short list of the exact stock phrases that mark machine-written Chinese prose (「眼中闪过一丝」 — "a flicker crossed his eyes" — plus A-not-B antithesis and narrator verdicts on how funny or sad a moment is). Positive vibe-words produce new clichés; banning specific strings is checkable.
3. Output is bounded. Word counts, paragraph counts, "don't recap, no meta, no options" appear in every continuation pack, because length creep is where continuation quality collapses first.
4. Genre physics get written as rules, not adjectives. Suspense = one new fact per pass, and each fact must open a new question. Combat = power has a cost, at least one reversal per beat. Romance = the relationship moves half a step. Each style encodes 3–5 rules like these instead of "write suspensefully".
5. Video follows the one-move-one-beat formula. One camera movement, exactly one action with a start and end pose, negatives for flicker and anatomy — mirroring what the video-model vendors' own prompt guides converge on.
6. Safety rails travel with the text. The visual templates carry their constraints (fictional adults, no public-figure or brand likeness) inside the prompt body, so they survive copy-paste into other tools.

## FAQ

**Are these templates English or Chinese?** The 14 continuation/options packs are Chinese prose instructions (they target Chinese webnovels and can be translated freely under the license). The 4 video shot templates and all 144 visual-bundle templates are English, since image/video models parse English reliably.

**Can I edit the templates?** Yes — CC BY 4.0 allows adaptation with attribution. Two requests baked into the design: keep the ban lists when you edit a continuation pack (they are the anti-drift payload), and keep the safety text in the visual packs.

**Why do some templates say "v2"?** Those went through a published revision that added the anti-AI-flavor discipline (externalized emotion, ban lists) after the first version tested weaker.

**Do I need Foreverse to use these?** No. The packs are plain prompt text; Foreverse is the one-tap path, not a dependency.

## Repository layout

```
prompts/    one .md per template: YAML frontmatter + verbatim text + placeholder docs
packs/      the 23 original pack JSON files, byte-identical to what shipped
LICENSE     CC BY 4.0
```

## Online Prompt Library & Foreverse App

- **Browse & copy online**: [foreverse.app/prompts](https://foreverse.app/prompts) · [Templates](https://foreverse.app/templates)
- **Foreverse Official App Hub (Android & iOS)**: [foreverse-app/foreverse](https://github.com/foreverse-app/foreverse) · [App Store](https://apps.apple.com/app/id6791037004) · [Google Play](https://play.google.com/store/apps/details?id=app.foreverse.android)
- **Companion Open-Source Repos**: [`character-card-skills`](https://github.com/foreverse-app/character-card-skills) · [`character-card-tools`](https://github.com/foreverse-app/character-card-tools) · [`zh-ai-flavor-rules`](https://github.com/foreverseapp/zh-ai-flavor-rules)

## License & attribution

[CC BY 4.0](LICENSE), © 2026 [Foreverse](https://foreverse.app). Use, adapt, and redistribute freely — credit "Foreverse" with a link to [foreverse.app](https://foreverse.app). Template text in `prompts/` is reproduced verbatim from the published packs; if a doc file and a pack JSON ever disagree, the JSON in `packs/` is the source of truth.
