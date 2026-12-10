# OpenAI GPT Image 官方提示词规则（提炼）

> 范围：只提炼 OpenAI 官方文档（developers.openai.com / platform.openai.com / learn.chatgpt.com）。
> 现行版本口径：官方 Image Prompting 指南当前以 GPT-Image-2.6（Sunburst / Flare）与 GPT-Image-2.5 为主线；ChatGPT 内置生图用 gpt-image-2。`gpt-image-1` 已于 2026-10-23 关停，不要再按 1 代写提示词。

## 实际打开过的官方来源（3）

1. https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide （Image Prompting 指南，官方 Cookbook）
2. https://platform.openai.com/docs/guides/image-generation （Image generation 指南，API 文档）
3. https://learn.chatgpt.com/codex/image-generation （ChatGPT Learn：Image generation）

## 一、提示词结构（官方推荐顺序）

- 按固定顺序写：**背景/场景 → 主体 → 关键细节 → 约束**；并写明用途（广告、UI 样机、信息图等），用途决定模型的「模式」和完成度。
- 复杂请求用**带标签的分段或换行**（Scene / Subject / Style / Constraints 分开写），不要挤成一长段。
- 格式不挑：短句、叙述段落、JSON 式结构、指令、标签都能用；选**最便于维护和修改**的格式，不要迷信特殊语法。
- ChatGPT 对话场景下，一条好提示词常常只需 1–3 句清楚的话：用途/受众、主体与动作、场景与构图与风格、画幅/光线/颜色/材质、约束，齐了即可。

## 二、具体化写法（把形容词换成可见细节）

- 写**材料、形状、质感、媒介**（照片、水彩、3D 渲染……），不要堆「8K / ultra-detailed / masterpiece」这类泛词。
- 要写实就**明说** “photorealistic” / “real photograph”，并用相机与构图语言（镜头、景别、视角、光线）去引导；相机参数只是外观线索，不保证物理精确。
- 光线要写**来源和性质**（soft diffuse、golden hour、高反差、光从哪来），不要只写「beautiful lighting」。
- 宽幅、电影感、低光、雨夜、霓虹等场景：写清**尺度、氛围、色彩**，不要只靠情绪词。
- 人物要写清：身体取景范围（如 “full body visible, feet included”）、相对尺度、视线方向、与物体的互动方式（“hands naturally gripping the handlebars”），姿势和动作才不会跑偏。
- 关键要求**重复写**：必须保持不变的条件在提示词里重申，编辑轮次里每轮都要重带保留清单。

## 三、参数与提示词分工（能用参数控制的，不要塞进提示词）

- `model`：要细节/布局/编辑精度 → Sunburst；要速度 → Flare。先用 Sunburst 立基线，达标后再试 Flare 能否平替。
- `quality`：控制可渲染的细节量（纹理、小字）。草稿用 `low`；小字、密集信息图、复杂图表用 `high`；2.5/2.6 的 Sunburst/Flare 另有 `xhigh` / `max`，只在延迟和成本允许时用。默认 `auto`。
- `complexity`（2.5/2.6）：控制渲染前的「规划量」，与 quality 是两回事。省略时默认 `high`。布局未定死、想让模型多规划构图 → high；只改一个细节的定向编辑 → 从 `low` 起步，减少殃及周边。调参时一次只动 quality 或 complexity 一个变量。
- `size`：自定义尺寸两边须为 16 的倍数，宽高比在 1:3 到 3:1 之间；常用 1024x1024 / 1536x1024 / 1024x1536。
- `background`：抠图素材设 `transparent` + PNG/WebP，并检查解码后的 alpha 通道；画出来的棋盘格不是真透明。后续编辑要重复声明保留透明背景。
- `n`：一次多出几张变体时调 n，不要靠重复发请求。

## 四、文字渲染

- 原文放进**引号**（或全大写），并写明它出现几次（如 “Render the tagline exactly once”）。
- 同时给排版约束：字体风格、字号感、颜色、位置、对齐、字距。
- 生僻词、品牌名按字母逐个拼写（letter by letter）。
- 明确写 “No extra text, no watermarks, no unrelated logos”，防止模型自加文字。
- 小字/多字体/密集标注时对比 `medium` 与 `high` quality；交付前逐字核对拼写与可读性——官方明说文字放置与清晰度仍可能出错。

## 五、编辑图（Edit）

- 句式固定为：**“change only X” + 逐项列出保留清单**（identity、geometry、layout、lighting、labels……）。局部编辑还要点名不能动的饱和度、对比度、箭头、机位、周边物体。
- 每轮迭代只改一件事：把上一轮输出作为下一轮输入，重复保留清单；发现漂移先回退对比，不要叠加更多指令。
- 需要某一部分**像素级不变**时：把批准的编辑结果合成回原图，不要指望模型自己保住。
- 遮罩（mask）编辑：mask 与原图同格式同尺寸、必须带 alpha 通道；mask 只作用于第一张输入图。官方明说 mask 是**提示式引导**，形状不会被完全精确遵循。
- 标注引导（markup，2.5/2.6）：原图作第一输入，另备一张**同尺寸透明 PNG** 标注层（圈、草图），用 `markup` 传入，提示词里写清圈内要改什么、其余保留什么，并要求成品里去掉标注本身；`markup` 与 `mask` 不能同用。
- Responses API 里可用 `action` 控制：`auto` 让模型自判生成/编辑，`generate` 强制新建，`edit` 强制编辑（无图上下文时报错）。注意 Responses 工具会**自动改写提示词**（revised_prompt 字段可查），排查问题先看它改成了什么。

## 六、多图输入与参考图

- 每张输入图按**序号 + 角色**引用：“Image 1: 场景照片；Image 2: 风格参考”，并写清它们如何组合、哪个元素移到哪里。
- 角色分工要显式：主体 / 风格 / 服装 / 背景各归一张图；用 foreground / background / left / right 等空间词定位合成关系。
- 风格迁移：只说“use the same style from the input image”并单独描述新主体；要迁移的是色板、质感还是媒介，最好点名。
- 草图转写实：先声明保留原布局、比例、透视，再补真实材料与光线，并加 “do not add new elements/text” 防自由发挥。
- `input_fidelity`：gpt-image-2 起**省略此参数**——模型对所有输入图一律高保真处理（代价是编辑请求的图像输入 token 更高）；仅 1/1.5 代有 high/low 之分（1-mini 只支持 low）。

## 七、一致性（角色 / 品牌元素跨图保持）

- 先做一张**可复用的角色参考图**（定妆）：写死外观、比例、服装、气质基调。
- 后续每张图：复用该参考图 + 换新场景，并**逐条重复角色的定义性细节**（同服装、同面部特征与比例、同色板），另加 “Do not redesign the character”。
- 换装类编辑：明说只换衣服，脸、五官、肤色、体型、姿势、发型、背景、机位、光线色温全部不变，衣服要按原姿势的身体几何自然贴合。
- 官方明确的上限：模型**仍可能**在多次生成间丢角色/品牌元素一致性——所以每轮出图后要逐项验（文字、身份、产品形状、标签是否完好），不要默认它记住了。

## 八、官方明确的注意事项

- 延迟：复杂提示词可能需要最长约 2 分钟。
- 构图控制仍有上限：结构化/版式敏感的精确摆放可能做不到，信息图要核对标签与事实关系，不只看外观。
- 幻灯片/图表类：把真实数字和标签直接写进提示词；模型可能自加数字，出图后逐个核对。
- 审核：`moderation` 可设 `auto`（默认）/`low`；被拦时错误码 `moderation_blocked` 带 stage（input/output）与粗分类，按提示改词重提，不要原样自动重试。
- 真人肖像：ChatGPT Learn 官方提醒——用真人形象要先有授权，尽量提供参考照；不要模仿具体品牌、产品、在世艺术家的作品，要求原创/通用设计。

## 未找到官方来源的部分

- ChatGPT 网页版/App 内针对普通用户的独立「生图提示词教程」页：**未找到官方来源**（官方只有上面 Learn 页的简短要点；其余细则以开发者文档为准）。
