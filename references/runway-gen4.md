# Runway Gen-4 提示词规则（官方提炼）

> 仅提炼自 Runway 官方帮助中心文档，调研日期 2026-12-10。

## 官方来源（实际打开过）

1. Gen-4 Video Prompting Guide — https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide
2. Camera Terms, Prompts, & Examples — https://help.runwayml.com/hc/en-us/articles/47313504791059
   - 注：该文示例输出为 Gen-4.5，但它是 Gen-4 提示词指南正文直接链接推荐的官方运镜术语库，术语体系通用，下文运镜词汇出自此文。

## 基本事实

- Gen-4 是图生视频模型：输入一张图 + 文本提示词，生成 5 秒或 10 秒视频。
- 输入图决定主体、构图、色彩、光线、风格；文本提示词只负责描述运动。

## 提示词结构

- 官方推荐的四个要素（按迭代顺序逐个叠加，不要一次全塞）：
  1. Subject motion（主体运动）
  2. Camera motion（镜头运动）
  3. Scene motion（场景/环境运动）
  4. Style descriptors（风格描述词：运动速度、运动风格、美学风格）
- 官方综合示例的结构：一句镜头+主体运动，一句场景反应，一句风格词。
  例：`a handheld camera tracks the mechanical bull as it runs across the desert. the movement disturbs dust that trails behind the mechanical creature. cinematic live-action.`

## 核心写法规则

- **从简开始、逐项迭代**：先写只包含最核心运动的基础提示词，跑通后每次只加一个新元素（主体运动→镜头运动→场景运动→风格词），便于定位哪个元素在起作用、出问题时好排查。
- **只写运动，不复述画面**：不要在文本里重复描述输入图中已有的外观细节（长相、服装、颜色），复述会削弱运动幅度或产生意外结果。
- **只用正向表述，禁止负面提示**：Gen-4 不支持负面表述，可能产生不可预测甚至相反的结果。要表达「不动」就写应该发生的状态：
  - ❌ `No camera movement. The camera doesn't move.`
  - ✅ `Locked camera. The camera remains still.`
- **用直接、简单、具体的物理动作**：把抽象概念翻译成模型能执行的身体动作。
  - ❌ 「主体体现出欢乐问候的本质……」
  - ✅ `The woman smiles and waves.`
- **不要用对话式/命令式语气**：不要写「can you please add…」这类请求句；要增删元素就直接描述元素如何出现或消失（如 `A dog excitedly runs into the scene from off-camera`）。
- **把每条生成当作一个单一场景**：5/10 秒内不要塞多次场景切换、多重主体动作或风格突变，指令互相矛盾会让模型无所适从。
- **主体用泛称指代**：用 "the subject" 或简单代词（she/he）指代主体，让模型专注于运动本身，而不是重新解读主体细节。

## 图生视频（输入图）规则

- 使用高质量、无视觉瑕疵的输入图，结果最好。
- 输入图是整个生成的视觉起点：主体、构图、色彩、光线、风格都由它确立，文本只需聚焦运动。

## 主体运动写法

- 描述身体动作、表情、手势即可，用泛称+简单动词：`The subject turns slowly.` / `She raises her hand.`
- 多个主体需要不同运动时，必须消歧：
  - 位置法：`The subject on the left walks forward. The subject on the right remains still.`
  - 简单标识法：`The woman nods. The man waves.`

## 场景运动写法（两种官方手法）

- **暗示法（insinuated）**：用形容词把运动藏进场景描写，结果更自然。例：`The subject runs across the dusty desert.`
- **直述法（described）**：单独一句写明环境反应，强调更强。例：`Dust trails behind them as they move.`
- 暗示法效果不够时，可多次暗示或补一句直述来加重。

## 镜头运动官方词汇（出自官方 Camera Terms 文）

### 景别（Shot sizes）

- Macro（微距特写）、Extreme close up（大特写）、Close up（特写）、Medium（中景，腰部以上）、Full（全景，全身）、Wide（远景，主体+环境）、Extreme wide（大远景）、Establishing（定场镜头）

### 机位角度（Angles）

- Aerial（航拍）、High angle（俯拍）、Low angle（仰拍）、Bird's eye view（正上方鸟瞰）、Worm's eye view（正下方仰视）、Over the shoulder（过肩）、POV（第一人称视角）

### 构图（Composition）

- Leading lines（引导线）、Frame within frame（框中框）、Symmetrical（对称）、Negative space（留白）

### 运镜（Camera movements）

- Pan（摇镜，定点左右旋转）、Tilt up/down（俯仰摇）、Dolly（轨道前后移）、Push in（推近）、Pull back（拉远）、Truck（横移，与主体平行）、Tracking（跟拍）、Pedestal（垂直升降，机位整体上下）、Crane/Jib（摇臂升降）、Orbit（环绕）、Arc（弧线绕行）、Zoom（变焦）、Crash zoom（急速变焦）、Whip pan（甩镜，带运动模糊）、Handheld（手持，带自然抖动）、Steadicam（斯坦尼康，行走平滑跟拍）、Gimbal（云台平滑移动）、Static（完全静止）

### 焦点（Focus）

- Deep focus（深焦，全程清晰）、Soft focus（柔焦）、Rack focus（焦点转移）、Shallow focus（浅焦/浅景深）

### 运镜使用要点

- 术语可以混搭组合（官方鼓励），尤其电影化序列。
- 写大幅运动时，描述运动过程中每个阶段「画面里出现什么、揭示什么」。
- 要真·静止镜头很难（模型天生倾向于动）：正向描述画面内应发生的运动和元素进出画面的方式，并可直接加官方给的强化句：
  `The camera is entirely motionless for the duration of the scene, with movement only occurring from the subject.`
- Gen-4 指南正文内出现的运镜风格词：locked（锁定）、handheld（手持）、dolly、pan、tracking 等，可写运动风格、跟随主体或独立穿行环境、焦点变化。

## 风格描述词（Style descriptors）

- 用于表达：运动速度、总体运动风格（如 live action 真人实拍感、smooth animation 流畅动画、stop motion 定格）、美学风格。
- 可以附在提示词末尾，也可写进正文。

## 官方示例（结构参考）

- `the handheld camera tracks the mouse as it scurries away.`（手持跟拍，一句搞定）
- `the woman inspects her reflection in the mirror. the surface of the mirror bubbles with large, organically-shaped translucent bubbles in varying sizes. locked camera`（主体动作 + 场景运动 + 锁定镜头）

## 注意事项清单

- ❌ 负面表述（no / doesn't / don't 描述要避免的东西）
- ❌ 复述输入图的外观细节
- ❌ 抽象概念词代替具体动作
- ❌ 对话式、命令式请求句
- ❌ 一条提示词塞多个场景/多次切换/互相矛盾的指令
- ✅ 简单起步、一次加一个元素迭代
- ✅ 输入图高质量无瑕疵
- ✅ 主体用泛称，多主体用位置或标识消歧
