# media-prompt-craft

主流图片 / 视频生成模型的**官方**提示词写法汇总 —— 给 AI agent 用的 skill。

2026-12-10 调研提炼，**只采用各厂商官方文档与官方指南**（OpenAI、Google、Midjourney、Runway、Luma、可灵、字节跳动火山引擎），不用任何第三方教程。每份分册开头列出实际查阅的官方来源；官方未覆盖的点在分册末尾如实标注「未找到官方来源」。

## 覆盖模型

| 类型 | 模型 | 分册 |
| --- | --- | --- |
| 图片 | GPT Image（OpenAI） | `references/openai-gpt-image.md` |
| 图片 | Nano Banana / Gemini 生图（Google） | `references/google-nano-banana.md` |
| 图片 | Midjourney（现行 V9） | `references/midjourney.md` |
| 图片 | Seedream（字节跳动火山引擎 / 即梦） | `references/seedream.md` |
| 视频 | Veo / Flow（Google） | `references/google-veo.md` |
| 视频 | Runway Gen-4 | `references/runway-gen4.md` |
| 视频 | 可灵 Kling（快手） | `references/kling.md` |
| 视频 | Luma Dream Machine | `references/luma.md` |
| 视频 | Seedance（字节跳动火山引擎 / 即梦） | `references/seedance.md` |
| 实战（非官方） | 真人 AI 短剧全流程（抖音创作者教程提炼） | `references/creator-workflow-live-action.md` |

## 用法

把整个目录放进你的 agent 的 skills 目录（如 `~/.agents/skills/media-prompt-craft/`）。agent 在写生图 / 生视频提示词前，先读 `SKILL.md` 总纲，再按目标引擎读对应分册组装提示词。

总纲包含跨模型通用规则（多家官方口径一致的部分），例如：

- 图片：叙事描述优于关键词堆叠；编辑定式「只改 X + 逐项保留清单 + 每轮只改一件事」
- 视频：图生视频只写运动、不复述画面；单镜头只给一个主运镜；负面提示与台词符号各家规则不同、严禁混用

## 注意

官方口径迭代很快（如 Midjourney `--cref` 已淘汰、Veo 台词标点已改），本 skill 是 2026-12-10 的快照；与最新官方文档冲突时以官方文档为准。
