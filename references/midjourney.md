# Midjourney 官方提示词规则（提炼）

> 范围：只提炼 docs.midjourney.com 官方文档。
> 现行版本口径（以官方 Version 页为准）：**默认版本已是 V9**（2026-12-09 起为默认）——更贴提示词、提示词可比 V8.2 长约 4 倍、文字渲染更可靠、新增 `--thinking`。V8.2 的 Edit Model 取代了旧的 Character Reference / Omni Reference / Retexture；Omni Reference 只在 V7 可用。下文每条都标注适用版本，别把旧参数往新版本上套。

## 实际打开过的官方来源（13）

1. https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics （Prompt Basics）
2. https://docs.midjourney.com/hc/en-us/articles/32859204029709 （Parameter List）
3. https://docs.midjourney.com/hc/en-us/articles/32199405667853 （Version）
4. https://docs.midjourney.com/hc/en-us/articles/31894244298125 （Aspect Ratio）
5. https://docs.midjourney.com/hc/en-us/articles/32196176868109 （Stylize）
6. https://docs.midjourney.com/hc/en-us/articles/32099348346765-Chaos-Variety （Chaos）
7. https://docs.midjourney.com/hc/en-us/articles/32173351982093 （No）
8. https://docs.midjourney.com/hc/en-us/articles/32634113811853 （Raw）
9. https://docs.midjourney.com/hc/en-us/articles/32390120435085 （Weird）
10. https://docs.midjourney.com/hc/en-us/articles/32040250122381 （Image Prompts）
11. https://docs.midjourney.com/hc/en-us/articles/32180011136653 （Style Reference）
12. https://docs.midjourney.com/hc/en-us/articles/36285124473997 （Omni Reference）
13. https://docs.midjourney.com/hc/en-us/articles/48495453462797 （Edit Model）

## 一、提示词写法（官方 Prompt Basics）

- **短而简单通常最好**：用短语清楚描述「想看见什么」，像给人看一张快照；避免长清单和详细指令，会把过程搞糊涂。
  - 反例：“Show me a picture of lots of blooming California poppies, make them bright…”；正例：“Colored pencil illustration of bright orange California poppies”。
  - 注意版本差：V9 官方说提示词可比 V8.2 长约 4 倍且跟随更紧——「短」仍是默认起手式，复杂场景在 V9 上可以适度展开，但不要回到清单堆砌。
- **用词要准**：用具体同义词（big → huge / gigantic / enormous），措辞直接影响结果。
- **数量要明确**：复数词含糊，写具体数字（“three cats”）或集合名词（“flock of birds”）。
- **只写想要的**：正文里描述要出现的元素；写「没有蛋糕」蛋糕照样可能出现——排除一律走 `--no`，不要在正文里否定。
- **细节取舍**：细节越少，变化越多、控制越少；重要元素必须写进来。官方给的检查维度依次是：
  - Subject（谁/什么）→ Medium（照片/绘画/插画/雕塑等形式）→ Environment（室内外/地点）→ Lighting（soft / ambient / neon / studio…）→ Color（色调）→ Mood（氛围）→ Composition（portrait / headshot / closeup / birds-eye view 等取景）。
- 结构公式：`[文本提示词] [图片参考] [参数]`，参数永远在最后。

## 二、参数格式纪律（Parameter List 官方三条）

- 参数一律放在提示词**末尾**，参数之后不要再写正文。
- 正文与 `--` 之间留**一个空格**（`poppies--ar 2:3` 是错的）。
- 参数内部**不用任何标点**（`--ar 2:3,` 是错的）；两个连字符中间不要加空格。

## 三、影响最大的参数（按官方现行版本）

### 画幅与版本

- `--ar` / `--aspect`：宽高比，默认 1:1。不接受小数（写 139:100，不要 1.39:1）；可直接拿目标像素约分（1920x1080 → 16:9）。V7/V8/V9 最大 14:1（HD 图 4:1）；极端比例是实验性的、结果不可控；放大后比例可能微变。`--ar` 不是最终像素尺寸，尺寸还取决于版本与放大器。
- `--v` / `--version`：切换模型版本。默认 V9；同一条提示词在不同版本下出图逻辑不同，复现旧效果要显式带版本号。

### 风格强度与发散度

- `--stylize` / `--s`：艺术化强度，0–1000，默认 100。低 = 紧贴提示词、偏字面；高 = 模型自由发挥、更艺术但可能偏离细节。要精确还原主体时压低，要氛围感时调高。
- `--chaos` / `--c`（网页端叫 Variety）：四张结果之间的差异度，0–100，默认 0。越高四张越不同、越不贴提示词；探索构图时调高，定稿收敛时归低。
- `--raw`：关掉 Midjourney 的自动美化「自动驾驶」。简单提示词下更容易出真实照片感；提示词本身写得细时，Raw 让文本对最终观感的控制力更强。Edit Model 里官方也推荐用 `--raw` 提高指令权重。V5.1 起可用。
- `--weird` / `--w`：怪诞/实验程度，0–3000，默认 0；与 seed 不完全兼容，只在想出格时用。

### 排除

- `--no`：排除清单，逗号分隔多项（`--no fruit, apple, pear`），等效于给该部分 -0.5 的多提示词负权重。
- 坑：审核系统把 `--no` 后每个词**独立**解读——`--no modern clothing` 会被读成「no modern」+「no clothing」，可能误触警告；这种情形改在正文里写清想要的服装，不要用 `--no` 绕。

### 参考图体系（四种，别混用）

- **Image Prompts（图 + 文）**：影响新图的内容、构图、颜色，是「灵感」不是复制。正文要写全最终图想要的一切，而不是写「如何修改参考图」。多图无文 = 混合（Blend 式）；多图 + 文 = 用文字补参考图里没有的细节。参考图先裁成目标画幅效果最好。
  - `--iw`（Image Weight）：参考图影响权重，默认 1；V7/V8.1 范围 0–3，Niji 7 为 0–2。纯图片无文本的提示词不能配 `--stylize` / `--weird`。
- **Style Reference `--sref`**：只迁移风格（颜色、媒介、质感、光线），不复制物体和人。V6 起可用。
  - 官方最佳实践：配 sref 时**正文保持简单**，不要写与参考图冲突的风格词；正文只描述「看见什么内容」，不要写「照这张图的风格做」这类指令句（反例：“the look of this image but a dog”；正例：“detailed portrait of a dog”）。风格实在出不来时，再补与参考图一致的风格词。
  - `--sw`（Style Weight）：风格影响强度 0–1000，默认 100（与 Moodboards 不兼容）。
  - 风格代码：`--sref <数字代码>` 用官方内置风格库；`--sref random` 随机抽一个，出图后会固化成具体代码，reroll/变体保持同一代码。上传的图**不能**生成风格代码。
  - `--sv`：sref 算法版本。V7 有 6 个版本、默认 `--sv 6`（`--sv 4` 是 2025-06-16 前的旧 V7 模型）；V6 默认 `--sv 4`。老代码效果变了就用 `--sv 4` 或切回 V6。用 sref 必须同时有文本提示词；图片格式限 png/gif/webp/jpg/jpeg。Discord 下可给不同 sref 分别加权：`--sref URL1::2 URL2::1`。
- **Omni Reference `--oref`（仅 V7）**：把参考图里的人物、物体、载具、生物放进新图，**只能用一张图**；GPU 耗时 2 倍；与 Fast/Draft 模式和 `--q 4` 不兼容，结果不能直接用 Vary Region / Pan / Zoom Out。
  - `--ow`（Omni Weight）：1–1000，默认 100；除非 stylize 很高，一般压在 400 以下，太高结果不可控。stylize/`--exp` 越高，越要同步调高 ow 抢影响力。
  - 官方最佳实践：文字提示词和参考图同等重要，场景细节靠文字补；想换风格时把目标风格写在提示词**开头和结尾各一次**，并适当降低 ow，同时用文字重申要保留的外形特征；多角色可以放进同一张参考图再用文字分别描述；雀斑、衣服 logo 这类精细细节可能对不准。
- **Edit Model `--edit`（V8.1 / V8.2；V9 的编辑也走它）**：现行的人物/物体参考与编辑方案，**取代** Omni Reference、Character Reference 和 Retexture。
  - 最多 **4 张**参考图（Discord：`--edit` 后空格分隔多个 URL）；可做文字指令改图、多图合成、换视角、换质感（retexture），Editor 里还能局部重绘（inpaint）与扩图（outpaint）。
  - 写法变了：传统 MJ 提示词是「描述画面」，Edit Model 可以**直接下指令**（会话式），两种都可试。
  - 它自动匹配第一张上传图的画幅；想改画幅在提示词里加 `--ar`（默认设置里的画幅不会自动生效）。
  - 多角色特征互相串味时，官方 tip：把多个角色先合成**一张**参考图再喂。
  - 配合 `--sref` / Moodboards 做 retexture 时，官方建议在正文里把目标风格**用文字再描述一遍**，帮助风格更稳定地「激活」。
  - 不兼容 `--tile`，结果不兼容 Remix。

### 复现与出图规格

- `--seed`：固定随机种子做对照实验；官方 Version 页注明 V8/V9 的 seed 结果约 99% 一致（不是 100% 复刻）。
- `--hd` / `--sd`（V8.1 起）：HD 出 2048px，SD 出 1024px；要交付大图直接上 `--hd`，别指望小图放大。
- `--q` / `--quality`：**仅 V7**（取值 1/2/4）；官方 Version 兼容表显示 V8/V9 已无此参数——新版本不要再写 `--q`。

## 四、关于 `--cref`（Character Reference）的重要版本说明

- `--cref` **已不在官方现行 Parameter List 中**。官方 Edit Model 页明确：Edit Model「取代了 Omni Reference 与 Character Reference」；Version 页也确认 V8.2 起 Edit Model 接管人物一致性，V9 编辑时沿用 V8.2 Edit Model 且官方称其「更能保持人脸与角色在不同场景间的一致」。
- 结论：新流程做角色一致性 → 用 Edit Model 多参考图（最多 4 张）；只有明确停留在 V7 时，才用 `--oref` / `--ow`；`--cref` / `--cw` 只作旧版本历史参数，不要写进现行提示词。

## 未找到官方来源的部分

- V9 专属的独立提示词教程页：**未找到官方来源**（V9 的提示词相关口径目前只见于 Version 页与官方 Version 9 博文的概述，细则仍以 Prompt Basics 为准）。
- `--exp` 参数的独立文档页：本次**未打开**其官方专页（仅在 Omni Reference 页被提及为影响因素），其取值与细则标注为未核实，不要凭第三方说法使用。
