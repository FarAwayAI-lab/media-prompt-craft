# Veo 官方提示词规则（仅 Google 官方来源提炼）

> 适用模型：Veo 3 / Veo 3.1（含 Flow 中的图生视频、ingredients、first/last frame 用法）。提炼日期：2026-12-10。

## 实际打开过的官方来源（4 个）

1. https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 — Google Cloud Blog 官方《Ultimate prompting guide for Veo 3.1》（2025-10-16）：五段公式、摄影语言、声音、负面提示、三大高级工作流。
2. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide — Google Cloud 官方文档《Video generation prompt guide》：提示词解剖（主体/动作/场景/机位/运动/镜头/风格/时间/音频/电影术语/负面提示）。
3. https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice — Google Cloud 官方文档《Best practices for generating videos》：图生视频、角色与声音一致性、台词标点现行口径。
4. https://deepmind.google/models/veo/prompt-guide/ — Google DeepMind 官方《How to create effective prompts with Veo 3》。

## 提示词结构

### 公式 A：Cloud Blog 五段公式（Veo 3.1 主推）
`[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`
- Cinematography：镜头工作与构图（景别、运镜、镜头/焦点）。
- Subject：主体/焦点对象。
- Action：主体在做什么。
- Context：环境与背景元素。
- Style & Ambiance：整体美学、情绪、光线。
- 官方示例：`Medium shot, a tired corporate worker, rubbing his temples in exhaustion, in front of a bulky 1980s computer in a cluttered office late at night. The scene is lit by the harsh fluorescent overhead lights and the green glow of the monochrome monitor. Retro aesthetic, shot as if on 1980s color film, slightly grainy.`

### 公式 B：官方文档版要素清单（不必每条都用）
Subject → Action → Scene/Context → Camera angles → Camera movements → Lens and optical effects → Visual style（Lighting / Tone or mood / Artistic style / Ambiance）→ Temporal elements → Audio → Cinematic terms。
- 官方总则：**把想法拆成组件是最有效的引导方式**；要素不必全用，但要理解每个要素的作用。
- DeepMind 版要素：Shot framing and motion、Style、Lighting、Character descriptions、Location、Action、Dialogue——并强调「细节越具体，结果越可控」（如 "a woman in her twenties with wavy brown hair and light freckles" 远胜 "a brown-haired woman"）。
- 最佳实践总则：提示词要清晰、直接、消除歧义；口语化含糊表达（"like, a dude, kinda sad"）是官方点名的反例。

## 各要素写法

### Subject（主体）
- 具体化避免泛化产出：可用职业（"a seasoned detective"）、品种（"a playful Golden Retriever puppy"）、具体物件（"a vintage typewriter"）；多人/多物可同框组合。
- 人物要写足外观细节：年龄段、发型发色、面部特征、服装、表情。

### Action（动作）
- 写「动词」：基础运动（walking, running, spinning…）、互动（talking, cooking, reading…）、情绪表情（smiling, concentrating deeply…）、微动作（a subtle nod, fingers tapping impatiently, eyes blinking slowly）。
- 可以按时间顺序编排动作与情绪变化（官方例：切开书脊→取出芯片→听见响动→眼神骤变→扫视房间），一条提示词内讲一个小段落。

### Scene / Context（场景）
- 写清 where + when：室内/室外地点、时段（golden hour, twilight, pre-dawn）、天气（light drizzle, gentle snowfall, swirling fog）、时代/世界观（1920s jazz club, cyberpunk alleyway）、氛围细节（floating dust motes in a sunbeam, reflections on wet pavement）。

### Camera angles（机位/景别，官方词表）
eye-level shot / low-angle shot / high-angle shot / bird's-eye view (top-down) / worm's-eye view / dutch angle (canted) / close-up / extreme close-up / medium shot / full shot (long shot) / wide shot (establishing shot) / over-the-shoulder shot / POV shot。
- **官方警告：部分高级机位并未官方支持，效果与可靠性随提示词而变。**

### Camera movements（运镜，官方词表）
static shot (fixed) / pan (left/right) / tilt (up/down) / dolly (in/out) / truck (left/right) / pedestal (up/down) / zoom (in/out) / crane shot / aerial shot (drone shot) / handheld (shaky cam) / whip pan / arc shot。
- Cloud Blog 补充常用词：dolly shot, tracking shot, crane shot, aerial view, slow pan, POV shot；构图词：wide shot, close-up, extreme close-up, low angle, two-shot。
- 官方定位：Cinematography 是整条提示词里**传达基调与情绪最有力的工具**。

### Lens and optical effects（镜头/光学，官方词表）
wide-angle lens / telephoto lens / shallow depth of field (bokeh) / deep depth of field / lens flare / rack focus / fisheye lens effect / vertigo effect (dolly zoom)。
- **官方警告：部分高级镜头未官方支持，效果因提示词而异。**

### Visual style & aesthetics（风格四件套）
- Lighting：自然光（soft morning sunlight, moonlight）、人工光（flickering candlelight, harsh fluorescent, pulsating neon）、电影布光（rembrandt lighting, film noir deep shadows, high-key / low-key）、效果光（volumetric lighting, backlighting silhouette, golden hour glow）。
- Tone or mood：joyful / melancholy（muted colors, slow pace）/ suspenseful / serene / epic / futuristic / vintage（sepia, grainy, "1980s vaporwave"）/ romantic / horror。
- Artistic style：photorealistic（"shot on 8K camera"）、cinematic（"shot on 35mm film", "anamorphic widescreen"）、动画（Japanese anime, Pixar-like 3D, claymation, stop-motion, cel-shaded）、艺术流派（Van Gogh, surrealist, Art Deco）、媒介感（watercolor coming to life, charcoal sketch animation）。
- Ambiance：色板（monochromatic, muted earthy tones, warm autumnal）、大气（thick fog, heat haze, magical glowing particles）、质感（rough-hewn stone, polished chrome, velvety fabric）。
- DeepMind 补充：**先定风格再写画面**——开头就声明 realistic / animated / stop-motion 等类型；可用台词定基调（幽默、戏剧等）。

### Temporal elements（时间元素）
slow-motion / fast-paced action / time-lapse；短片内的渐变过程（a flower bud slowly unfurling, dawn breaking）；节奏（pulsating light, rhythmic movement）。长周期事件要考虑片段时长上限。

### Audio（音频，单独成句写）
官方文档：音频用**单独的句子**描述，分三类——
- Sound effects：具体声响（"the sound of a phone ringing", "water splashing"）。
- Ambient noise：环境底噪（"the sounds of city traffic and distant sirens", "the quiet hum of an office"）。
- Dialogue：台词或旁白，可指定音色/口音/语气（"a voiceover with a polished British accent speaks in a serious, urgent tone"）。
- Cloud Blog 的标签写法：`SFX: thunder cracks in the distance`、`Ambient noise: the quiet hum of a starship bridge`。
- DeepMind 写法：把音频写进正文或单列 `Audio:` 段（如 `Audio: Crunchy, sugary typing sounds, delighted giggles`）。

### 台词标点：官方口径有版本差异（重要）
- **现行最佳实践（Cloud 文档，最新口径）：台词用冒号、不要引号**——`A woman says: My name is Clara.` 引号会让模型把台词渲染成画面文字。
- 旧口径：Cloud Blog 的 Veo 3.1 指南（2025-10-16）与 DeepMind Veo 3 指南写的是用引号标台词（`A woman says, "We have to leave now."`）。
- 执行建议：以最新文档为准，用冒号不用引号；在 Flow 等界面若沿用旧版引擎再视情况调整。

### Cinematic terms（剪辑术语）
match cut / jump cut / establishing shot sequence / montage / split diopter effect 可直接写进提示词指定剪辑手法。

## 图生视频（官方用法）

### 通用（首帧图生视频）——最佳实践四条
1. **源图质量决定上限**：源图就是视频的第一帧，清晰、构图好的图才有连贯高质量的产出；人物细节、光线、画风都从源图继承。
2. **只写运动，不复述画面**：源图已提供主体、场景、风格，提示词只写运动——复述图中人物/背景/光线会干扰模型、导致产出变差（官方明示 Not recommended）。
3. **指代人物用泛称**："the subject"、"the woman"、"he/she/they"，不要重新描述长相。
4. **三类运动可单用可组合**：
   - Camera Motion（镜头动、场景静，最简单可靠）：`Slow dolly in on the subject.`
   - Subject Animation（主体动，适合细微拟真动作）：`The character's hair and clothes flutter gently in the wind.`
   - Environmental Animation（环境动）：`Fog rolls in slowly across the landscape.`

### Ingredients to video（多参考图，Veo 3.1）
- 提供场景、角色、物件或风格的参考图，在多个镜头间保持元素一致；3.1 起该功能带音频生成。
- 官方工作流：先用 Nano Banana 为每个角色和场景各生成一张参考图，再在提示词里逐一点名引用：`Using the provided images for the detective, the woman, and the office setting, create a medium shot of the detective behind his desk. He looks up at the woman and says in a weary voice, …`——同一组 ingredients 可反复生成正反打镜头。

### First and last frame（首尾帧，Veo 3.1）
- 给首帧图+尾帧图，模型生成两帧之间的自然过渡（含音频）。
- 提示词只写**过渡本身**：镜头如何运动、画面如何变化。官方例：`The camera performs a smooth 180-degree arc shot, starting with the front-facing view of the singer and circling around her to seamlessly end on the POV shot from behind her on stage.`
- 官方工作流：首尾两帧都先用 Nano Banana 生成（同一角色、两个机位），再交给 Veo 补间。

### Timestamp prompting（一条片内多镜头，Cloud Blog 工作流）
- 用时间戳分段导演一条 8 秒内的多镜头序列，每段自带机位/动作/音效：
  - `[00:00-00:02] Medium shot from behind …`
  - `[00:02-00:04] Reverse shot … SFX: …`
  - `[00:04-00:06] Tracking shot … Emotion: Wonder and reverence.`
  - `[00:06-00:08] Wide, high-angle crane shot … SFX: A swelling, gentle orchestral score begins to play.`

## 角色与声音一致性（最佳实践官方三招）
1. **建角色档案**：给角色起名字 + 定声音风格，写全不可变特征：体型与年龄、发色发型、面部结构、眼色眼型、标志性特征。
2. **整段复制复用**：每个新场景的提示词里原封不动粘贴整段角色描述，只改动作与场景部分。
3. **同 seed**：跨场景使用相同 seed 参数保持视觉、风格与声音一致。

## 负面提示（官方）
- 文档版规则（Video generation prompt guide）：负面提示里**只列名词/元素，不要用指令性语言**，不要写 "no"、"don't"（反例："no walls"、"don't show walls"）；正例：负面提示写 `wall, frame` 表示不要墙和画框。官方示例负面串：`urban background, man-made structures, dark, stormy, or threatening atmosphere`。
- Cloud Blog 版规则（正文内排除）：在正文里**正向描述你想排除后的画面**——写 "a desolate landscape with no buildings or roads"，而不是抽象地说 "no man-made structures"。
- 两种写法按入口区分：有独立 negative prompt 字段时用名词清单；只能写正文时用正向场景描述。

## 官方注意事项
- Veo 3.1 规格（Cloud Blog）：720p/1080p；画幅 16:9 或 9:16；单条 4/6/8 秒；生成视频带 SynthID 水印；Add/remove object 功能目前走 Veo 2 且不生成音频。
- **短片只讲一个场景**：官方最佳实践明确反对在一条短片提示词里串联 A→B→C 多个事件（会糊成一团），应拆成多条片段分别生成再剪辑。
- 安全过滤：提示词与上传照片都会过安全过滤，违反负责任 AI 准则的内容会被拦截。
- 复杂快节奏场面：DeepMind 建议「不留任何想当然」，把动作写成逐帧式的 play-by-play 详细编排。
- 可以用 Gemini 帮写/扩写提示词（官方两处都提到 prompt enhancement with Gemini）。
- **未找到官方来源的部分**：官方指南未给出「提示词最优字数/长度」的数值标准；Flow 界面内的专属参数（如 Flow 里的 credits、界面选项）不在上述文档覆盖范围内，本次未在官方页面中找到 Flow 专属的提示词规范页，故未收录。
