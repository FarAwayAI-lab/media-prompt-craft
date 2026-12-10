# Luma Dream Machine 提示词规则（官方提炼）

> 仅提炼自 Luma 官方学习中心（lumalabs.ai/learning-hub）与官方 API 文档（docs.lumalabs.ai），调研日期 2026-12-10。

## 官方来源（实际打开过）

1. Dream Machine Guide: Best practices — https://lumalabs.ai/learning-hub/best-practices
2. Dream Machine Guide: How to Use Keyframes? — https://lumalabs.ai/learning-hub/how-to-use-keyframes
3. Dream Machine Guide: How to Use Camera Motion? — https://lumalabs.ai/learning-hub/how-to-use-camera-motion
4. Video Generation（官方 API 文档，Ray 2 / Ray 2 Flash）— https://docs.lumalabs.ai/docs/video-generation

> 说明：Luma 官方帮助中心（freshdesk）曾有一篇《Understanding Prompting for Dream Machine: Positive vs Negative》一文，本次访问时已返回 404 下线，故未收录；下文「正向描述」相关规则出自仍在线的官方 Best practices 与 API 文档。

## 提示词结构与基本写法（官方 Best practices）

- **用自然语言、详细描述**：把提示词当作和 Dream Machine 对话，具体写明风格、情绪、光线和想要的元素；多用形容词和明确的描述词，越具体越准确。
  - 一般：`The cover of a magazine, cyberpunk fashion`
  - 更好：`A magazine cover showcasing high fashion with cyberpunk elements`
- 可以在提示词里直接要求画面文字：如 `a poster with text that reads "Dream Machine"`，官方鼓励大胆尝试文字样式。
- **审美关键词复用**：记录对自己 consistently 有效的关键词（如 minimalist、surreal、watercolor），跨提示词复用以保持项目视觉风格统一。
- 迭代工作流：从宽泛想法开始，逐步 Modify/refine 细化，不要指望一稿到位。

## 官方高级功能与提示词的配合（Best practices 列明）

- **Modify**：用一句话描述具体修改，如 `Make the colors warmer and add more trees.`
- **Styles**：套用预设美学（如 Anime、Cinematic）对齐情绪。
- **Character Reference**：上传人物图后，在提示词前加 `@character` 保持角色一致性与个性化。
- **Visual Reference**：上传风格参考图后，在提示词前加 `@style` 指定物体/画面设计风格。
- **Camera Motion**：用 Pan、Orbit、Zoom 等选项给视频加电影化运动（详见运镜一节）。
- **Extend & Keyframes**：向新的视觉目标平滑过渡、延长视频（详见关键帧一节）。
- **Loop**：提示词里加上 "loop" 或 "looping video" 即可生成循环视频。
- **Board 上下文保持**：同一 Board 内模型会「记住」之前的生成并在此基础上延续，可用连续提示词推进（如依次「Add a golden hour glow.」→「Include a small cottage in the distance.」→「Transition into a starry night with fireflies.」）；还可直接说 `Help me with ideas` 让它给灵感。

## 关键帧 / 图生视频（官方 Keyframes 指南）

- **Start frame（首帧）**：动画的开场图，定义视频的初始样貌；可上传自己的图片或用 Dream Machine 生成的图。
- **End frame（尾帧）**：最后一个关键帧，设定动画的终点画面，模型生成向它平滑过渡的视频。
- **关键帧+文本提示词**：可在首尾帧之外附加文本提示词，引导过渡方式或补充细节，官方示例：`transition from sunset to starry night`。
- 用法要点：首帧定「从哪开始」，尾帧定「到哪结束」，提示词定「怎么过去」。

## Extend（用关键帧延长视频）

- 官方流程（Keyframes 指南）：
  1. 先生成一段视频（默认 4 秒）。
  2. 点 **Extend**。
  3. 拖入 Board 中的图或上传一张图作为新的 image keyframe，它是延长段的目标画面。
  4. 生成后得到向新画面平滑过渡的延长视频，最长可达 9 秒。
- 适合叙事推进、给动画加层次。

## 运镜词汇（官方 Camera Motion 指南）

- 入口：网页端生成/上传图片后，在提示框输入 **Camera** 即可从菜单选择运镜； iOS 端双击提示栏后点星标图标选择。
- 官方运镜清单（共 12 种）：
  - **Pan Left / Pan Right**：镜头水平横扫画面。
  - **Orbit Left / Orbit Right**：绕焦点旋转，产生 3D 效果。
  - **Crane Up / Crane Down**：镜头垂直升降，增加高度感或纵深。
  - **Move Left / Move Right / Move Up / Move Down**：镜头沿各方向平移。
  - **Push In / Pull Out**：推近/拉远，营造亲近感或距离感。
- 运镜主要用于让静图「活」起来、增加运动与视角变化，官方定位是图生视频场景的电影化增强。

## API 层规则（官方 Video Generation 文档，Ray 2）

- 模型参数：`ray-2` / `ray-flash-2`；分辨率 540p / 720p / 1080p / 4k；时长如 `5s`；可设 `aspect_ratio`（如 16:9）与 `loop`（true/false）。
- **关键帧参数 `keyframes`**：
  - `frame0` = 首帧，`frame1` = 尾帧；每帧 `type` 可为 `image`（传图片 URL）或 `generation`（引用已有生成的 id）。
  - 首帧+尾帧同时给 = 在两帧间插值生成（interpolate）。
  - **Extend**：以已有 generation 作 frame0 向后延长，或作 frame1 生成其前置片段（generate video leading up to the provided video）；Extend/Interpolate 仅支持已生成的视频，且须等其状态为 `completed`。
  - 图片输入目前只能传自备 CDN 图片 URL。
- **运镜的 API 写法**：官方原话要点——「把 camera motion 的值直接写进 prompt 本身」。可调 `GET /dream-machine/v1/generations/camera_motion/list` 获取官方支持的运镜字符串数组（如 `camera orbit left`），把这些字符串原样写进提示词；与官方字符串句法相近的说法也能工作，但官方明确提醒**偶尔会发生不匹配（mismatches）**，优先用官方原字符串。
- **Concepts（概念）参数**：可用 `concepts` 数组传入运镜概念 key（如 `dolly_zoom`），可用清单通过 `/generations/concepts/list` 接口查询。

## 官方注意事项

- 提示词要具体：风格、情绪、光线、元素逐项写清，含糊的短语（如只给名词堆砌）效果差于完整的自然语言句子。
- 保持审美关键词的一致性，跨条复用同一组关键词维持项目风格统一。
- 善用 Board 的上下文延续做系列创作，而不是每条从零开始。
- 运镜字符串优先用官方 Camera Motion 列表的原文，相近改写偶有不匹配。
- API 传图只能用 CDN URL；Extend/插值前确认源视频状态为 completed。
- **未找到官方来源**：Luma 官方现行文档未给出「文生视频提示词公式/结构模板」（如主体+动作+运镜的固定句式）与负面提示词的官方写法指导；官方现行口径是自然语言详细描述 + 结构化功能（关键帧/运镜菜单/@引用）分开控制，不要用第三方流传的公式冒充官方规则。
