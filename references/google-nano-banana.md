# Nano Banana / Gemini 生图官方提示词规则（仅 Google 官方来源提炼）

> 适用模型：Gemini 2.5 Flash Image（Nano Banana 初代）、Gemini 3 Pro Image（Nano Banana Pro）、Gemini 3.1 Flash Image（Nano Banana 2）、Gemini Nano Banana 3。提炼日期：2026-12-10。

## 实际打开过的官方来源（3 个）

1. https://ai.google.dev/gemini-api/docs/image-generation — Gemini API 官方文档「Nano Banana image generation」，含 Prompting guide and strategies 与 Best Practices、Limitations。
2. https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/image-generation — Google Cloud 官方文档「Generate images with Gemini」（分辨率/宽高比配置、限制）。
3. https://docs.cloud.google.com/gemini/platform/models/capabilities/gemini-image-generation-best-practices — Google Cloud 官方文档「Gemini image generation best practices」。

## 总原则

- **写叙事性描述段落，不要堆关键词清单。** 官方 Best Practices 的全部条目都建立在「具体描述」上：把主体写成具体的视觉属性，而不是泛称（官方例子：不要写 "fantasy armor"，要写 "ornate elven plate armor, etched with silver leaf patterns, with a high collar and pauldrons shaped like falcon wings"）。
- **给出用途/意图（context and intent）**：说明这张图是做什么的，模型会据此调整构图与风格（官方例子："Create a logo for a high-end, minimalist skincare brand" 远好于只写 "Create a logo"）。
- **相机与光线提示放前面**：官方最佳实践明确建议 lead with photographic/cinematic direction，如 "85mm studio portrait"、"top-down flat lay"、"soft window sidelight"、"low-angle perspective"。
- **复杂场景按空间层次分步写**：先背景、再中景、最后前景主体，用 "First… Then… Finally…" 的分步指令（官方原例：先 misty forest at dawn 背景，再 foreground 的石坛，最后坛上放发光剑）。
- **用正向描述代替负面词（Semantic Negative Prompts）**：官方明确不要写 "no cars"，要把想要的画面正向说出来："an empty, deserted street with no signs of traffic"；Cloud 最佳实践版同例为 "an empty, deserted cobblestone street at dawn"。
- **迭代而不是重写**：官方建议用对话式多轮编辑做小步修改（"Make the lighting warmer"、"Keep everything the same, but change the character's expression to be more serious"），不要指望一次到位，也不要每轮重写整条提示词。

## 官方模板（直接套用）

### 1. 写实场景（Photorealistic scenes）
- 模板：`A photorealistic [type of shot] of a [subject description] in a [setting description]. [Description of the light]. Shot from a [camera angle] with a [lens type].`
- 要点：细节越具体控制力越强；写清镜头类型、拍摄角度、光线，并注明宽高比（如句尾 "Aspect ratio 16:9"）。
- 官方示例：`A photorealistic wide-angle shot of a vibrant coral reef teeming with tropical fish. Crystal-clear turquoise water with sunbeams filtering down from the surface, illuminating a sea turtle gliding gracefully over the coral. Shot from a low perspective with a wide-angle lens. Aspect ratio 16:9.`

### 2. 风格化插画 / 贴纸（Stylized illustrations & stickers）
- 模板：`A [style] of a [subject, with details about accessories or actions] doing [activity]. The design features [visual qualities, e.g., bold outlines, cel-shading, etc.] and [color/background preference].`
- 要点：明确艺术风格、媒介、线条与上色方式、配色；贴纸默认白底，要透明底需在 Nano Banana 3 上设 `response_format.background` 为 transparent。
- 官方示例：`A kawaii-style sticker of a happy red panda wearing a tiny bamboo hat. It's munching on a green bamboo leaf. The design features bold, clean outlines, simple cel-shading, and a vibrant color palette. The background must be white.`

### 3. 产品图 / 商业摄影（Product mockups & commercial photography）
- 模板：`A high-resolution, studio-lit product photograph of a [product description] on a [background surface/description]. The lighting is a [lighting setup, e.g., three-point softbox setup] to [lighting purpose]. The camera angle is a [angle type] to showcase [specific feature]. Ultra-realistic, with sharp focus on [key detail]. [Aspect ratio].`
- 要点：用摄影/布光术语写：布光方案+布光目的、机位角度+要突出的卖点、焦点落点。

### 4. 草图变成品（Bring something to life）
- 模板：`Turn this rough [medium] sketch of a [subject] into a [style description] photo. Keep the [specific features] from the sketch but add [new details/materials].`
- 要点：明确「保留什么」+「新增什么」两部分。

## 文字渲染（官方）

- 模板：`Create a [image type] for [brand/concept] with the text "[text to render]" in a [font style]. The design should be [style description], with a [color scheme].`
- 规则：
  - 要渲染的文字原文必须写明，并用描述性语言说明字体风格（如 clean, bold, sans-serif）和整体设计、配色。
  - 专业资产生产官方建议用 Gemini 3 Pro Image（文字保真更强）。
  - 官方限制条目：**先生成文字、再让模型把文字放进图里**效果最好（"Gemini works best if you first generate the text and then ask for an image with the text"）。
  - Cloud 最佳实践补充：颜色可直接写 HEX 码（如 `#1B4F9C`），字体可点名目标字体；密集排版/细小文字时把输出分辨率选 2K（默认只有 1K 上限）。

## 多图参考 / 图生图编辑（官方模板）

### 增删元素（Adding and removing elements）
- 模板：`Using the provided image of [subject], please [add/remove/modify] [element] to/from the scene. Ensure the change is [description of how the change should integrate].`
- 要点：必须写清新增元素如何融入原图（光影、透视、风格匹配）；模型会自动匹配原图的 style、lighting、perspective。

### 局部重绘 / 语义遮罩（Inpainting, semantic masking）
- 模板：`Using the provided image, change only the [specific element] to [new element/description]. Keep everything else in the image exactly the same, preserving the original style, lighting, and composition.`
- 要点：用对话语言圈定要改的部位，其余部分用 keep 条款锁死（官方例：只把蓝沙发换成棕色皮沙发，枕头和光线不变）。

### 风格迁移（Style transfer）
- 模板：`Transform the provided photograph of [subject] into the artistic style of [artist/art style]. Preserve the original composition but render it with [description of stylistic elements].`

### 多图合成（Advanced composition）
- 模板：`Create a new image by combining the elements from the provided images. Take the [element from image 1] and place it with/on the [element from image 2]. The final image should be a [description of the final scene].`
- 要点（Cloud 最佳实践）：多张参考图必须**显式标注每张图的角色**，用 1-based 指代（"the ceramic vase from image 1"、"the wooden table from image 2"），或用 displayName / 图前交错文字标签绑定角色。
- 输入图数量上限（官方 Limitations）：`gemini-2.5-flash-image` 最好 ≤3 张输入图；`gemini-3-pro-image` 高保真支持 5 张、总计最多 14 张；Nano Banana 3 / 2.1 / 3.1 Flash Image 单个工作流最多保持 4 个角色的相似度、10 个物体的保真度；Cloud 最佳实践对 Nano Banana 3 建议参考图 ≤14 张。

## 角色一致性（官方技巧）

- **360 视图法**：迭代式地逐个角度生成角色视图；**把之前生成的图带进后续提示词**以保持一致；复杂姿势要额外给一张目标姿势的参考图。
  - 模板：`A studio portrait of [person] against [background], [looking forward / in profile looking right / etc.]`
- **多轮编辑保持一致**：同一会话内留在同一个模型上；小步 in-place 编辑时不设 aspectRatio/imageSize（大改场景时才显式设置）；每轮加 explicit keep-clauses 锁定不变元素。
- **先定妆、后复用**：多图合成/编辑时用文字明确每个参考元素的身份与归属（见上「多图合成」标注规则），不要让模型猜哪张图管什么。

## 画幅与分辨率（官方配置，写提示词时配合使用）

- 宽高比预设共 14 种：`1:1, 3:2, 2:3, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:4, 4:1, 1:8, 8:1`；也可以在提示词文本里描述预设之外的比例（1:8 到 8:1 之间）或目标像素尺寸。
- 文生图不设宽高比时，模型会从提示词推断，推断不出时回退到 16:9——需要确定画幅必须显式设置。
- 编辑时不设宽高比：小幅原位编辑会保持输入图比例，大幅改造（换环境）不保证。
- 分辨率档位 1K/2K/4K/8K 是参数（imageSize），不是提示词内容；1K 快速迭代，2K 应对密集文字与细纹理，4K 印刷级。

## 官方注意事项 / 限制

- 所有生成图都带 SynthID 水印。
- 效果最好的语言列表含 EN、zh-CN、ja-JP 等；不在列表的语言效果不保证。
- 生图不支持音频输入；视频输入仅 Nano Banana 3 / 2.1 / 3.1 Flash Image / 3.1 Flash Lite Image 支持。
- 模型不保证严格按用户要求的图片数量输出；有时可能只输出文字——当 responseModalities 同时含 TEXT 与 IMAGE 时，提示词里要显式写 "Generate an image of…" 表明要图。
- 透明底 PNG：不要在提示词里提 "checkerboard"、"white background"、"solid background"，否则模型会把棋盘格/纯色背景画进图里；透明底必须配 PNG（配 JPEG 会报 400）。
- 上传图片前确认拥有相应权利；遵守 Google 生成式 AI 使用政策。
- **未找到官方来源的部分**：官方文档没有给出独立的「负面提示词字段」用法——Gemini 生图没有 negative prompt 参数，官方口径只有上文的「语义负面提示」（正向描述想要的画面）。任何声称 Nano Banana 有官方负面提示词写法的说法，本次在官方页面中未找到依据。
