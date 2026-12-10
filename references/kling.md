# 可灵 Kling 提示词规则（官方提炼）

> 仅提炼自快手可灵官方文档/官方博客（kling.ai、官方 API 文档），调研日期 2026-12-10。

## 官方来源（实际打开过）

1. 文生视频提示词指南（Kling Quickstart）— https://kling.ai/quickstart/text-to-video-prompt-guide
2. 图生视频指南（Kling Quickstart）— https://kling.ai/quickstart/image-to-video-guide
3. Kling VIDEO 3.0 模型用户指南（Kling Quickstart）— https://kling.ai/quickstart/klingai-video-3-model-user-guide
4. Kling AI Camera Control Guide（Kling 官方博客）— https://kling.ai/blog/kling-ai-camera-control-video-guide
5. 「可灵AI」API 接口文档（快手官方开放平台文档，已停止更新并指向 app.klingai.com 新版开发者文档）— https://docs.qingque.cn/d/home/eZQClW07IFEuX1csc-VejdY2M?identityId=1oEG9JKKMFv

## 提示词结构

### 文生视频官方公式

```
Prompt = 主体（主体描述）+ 主体运动 + 场景（场景描述）+（镜头语言 + 光线 + 氛围）
```

- 必填三件套：**主体、主体运动、场景**——构成一个视频场景最基础的单元。
- 可选项：镜头语言、光线、氛围，需要时再加。
- 主体描述：用多个短句罗列外观细节——体态表现、发型发色、服装配饰、面部特征、身体姿态等。
- 主体运动：直白描述运动或静止状态，且要适合 5 秒（短时长）内完成。
- 场景描述：交代前景、背景等环境元素，用几个短句勾勒，不要喧宾夺主，量要适合短时长画面承载。
- 镜头语言（Camera Language）：指景别/镜头类型与剪辑衔接——超广角、虚化（bokeh）、特写、长焦、低角度、高角度、航拍、景深等。官方特别注明：**镜头语言 ≠ 运镜控制**，两者要分开理解。
- 光线词例（官方列举）：环境光、晨光、日落、光影交错、丁达尔效应、人造光。
- 氛围：用元素描写烘托预期画面的情绪基调。
- 细化技巧：把「一只大熊猫在咖啡馆看书」逐项补细节（戴黑框眼镜、书放桌上、旁边一杯冒热气的咖啡、靠窗），画面越具体越可控；再加景别+虚化+氛围光+电影级色调，质感进一步提升。
- 官方也明确：公式只是参考，可以不拘泥于公式自由表达。

### 3.0 运镜博文的五要素说法

- 好提示词写清五件事：subject（主体）、environment（环境）、action（动作）、camera movement（运镜）、visual style（视觉风格）；运镜指令要具体但不要过载。

### 3.0 写实向结构（官方博文《How to Make Realistic AI Videos》，本次仅经搜索结果节选确认，未全文打开，仅作索引）

- 未全文打开官方来源，此处不展开。

## 图生视频官方公式

```
Prompt = 主体 + 运动，背景 + 运动 ……
```

- 核心只有两项：**主体 + 运动**。图生视频已给定场景，无需再描述场景，只需写图中主体和想要的运动。
- 多个主体各有运动时，按顺序逐个罗列。
- 必须点名主体再写动作：只写「戴上墨镜」模型无法理解指令主体，容易自行发挥（比如生成画展平移镜头）；写「蒙娜丽莎用手戴上墨镜」才可控；再加背景运动：「蒙娜丽莎用手戴上墨镜，背景中出现一道光线」。
- 官方示例风格（图生视频提示词普遍极短）：`Two people hugging each other` / `The little boy smiles at the camera` / `A cat is kneading dough in the kitchen` / `Flying dust and floating clothes`。

## 运镜词汇与写法（官方运镜博文）

### 官方推荐方向词

- Push in（推近）、Pull back（拉远）、Pan left / Pan right（左/右摇）、Tilt up / Tilt down（上/下摇）、Track forward（向前跟拍）、Orbit slowly（缓慢环绕）、Static camera（固定镜头）

### 运镜规则

- **一个镜头只设一个主要运镜**：同时要求推近+左摇+上摇+旋转+变焦+跟随会产生不稳定结果。
- 运镜要与主体动作绑定写，不要只写空泛的「cinematic camera movement」：✅ `camera slowly pushes in on the character's face as she turns toward the window`。
- 运镜要匹配场景用途：产品特写→慢推近；风景→拉远揭示；奔跑人物→跟拍。随机运镜会让画面难读。
- 官方运镜句式模板：
  1. 主体+运镜+目的：`Camera slowly pushes in on [subject] to emphasize [detail or emotion].`
  2. 起幅+落幅：`Start with [close/wide view], then [camera movement] to reveal [final view].`
  3. 运镜+速度+稳定性：`Slow, stable pan left across [scene], no sudden motion.`
  4. 分镜清单（Omni 多镜头）：逐镜编号，每镜一个任务（见多镜头一节）。
- 各运镜常见错误（官方）：
  - 推近：别同时叠加主体的大量变化（转身+行走+变表情+推近 = 不稳），主体动作保持简单。
  - 拉远：必须有明确的起始主体和要揭示的环境，场景太抽象模型不知道揭示什么。
  - 摇镜：避免主体与镜头反向快速运动，造成运动混乱；主体路径与镜头路径要易懂。
  - 俯仰摇：需要明确的上下结构关系（鞋→脸、地面→天空），没有纵向结构时俯仰会显得多余不稳。

### API 层运镜控制（官方 API 文档）

- `camera_control` 参数：不指定时模型按文本/图片智能匹配。
- 预定义运镜类型 `type`：`simple`（简单运镜）、`down_back`（镜头下压并后退/下移拉远）、`forward_up`（推进上移）、`right_turn_forward`（右旋推进）、`left_turn_forward`（左旋推进）。
- `simple` 类型下用 `config` 六选一（**只能有一个参数非 0**，其余必须为 0），每项取值 [-10, 10]：
  - `horizontal` 水平平移（负=左移，正=右移）
  - `vertical` 垂直平移（负=下移，正=上移）
  - `pan` 水平摇镜（绕 y 轴，负=左转，正=右转）
  - `tilt` 垂直摇镜（绕 x 轴，负=下转，正=上转）
  - `roll` 旋转运镜（绕 z 轴，负=逆时针，正=顺时针）
  - `zoom` 变焦（负=焦距变长视野变小，正=焦距变短视野变大）
- 不同模型版本/模式对运镜控制的支持范围不同，以官方能力地图为准。

## 负面词（negative_prompt）

- 官方 API 文档确认：`negative_prompt`（负向文本提示词）是正式参数，与正向提示词一样**字符上限 2500 个字符**（官方 API 文档 2024-09-19 更新说明）。
- **未找到官方来源**：可灵官方提示词指南（Quickstart 与 3.0 用户指南）未给出负面词的写法指导或推荐词表；网络上流传的负面词表均为第三方整理，本文不收录。

## VIDEO 3.0 专项规则（官方用户指南）

### 多镜头（Multi-Shot）

- 两种触发方式：
  - **Multi-Shot（智能分镜）**：打开开关后模型按提示词自动规划镜头切换、景别与角度；若场景更适合单镜头，模型会灵活调整。
  - **Custom Multi-Shot（自定义分镜）**：在 Multi-Shot 开关开启的前提下再点开，可精确设定每个镜头的数量、时长与内容，模型严格按提示词执行。
- 自定义分镜写法：逐镜编号+景别+内容，官方示例格式：`Shot 1, Low-angle rear wide shot, tracking behind the rider... Shot 2, Low-angle side close-up...`（每镜写明景别、机位、运镜）。
- 关闭 Multi-Shot 时默认生成单镜头视频。
- 对话正反打、交叉剪辑对话、画外音等电影语言模型可理解。

### 图生视频 + 元素一致性

- 上传图片后可通过「Bind Subject to Enhance Consistency」绑定已创建的元素（Element），锁定人物/物品/场景特征，推拉摇移中主体保持稳定不漂移、不消失。
- 元素创建方式：①录制/上传人物视频，系统自动提取外观与原生音色；②上传 2–4 张参考图创建元素，人物元素可绑音色。
- 元素已绑音色时，不要在提示词里重复设定音色。

### 原生音频与对白写法

- 在提示词里把台词直接配给角色，模型自动匹配说话人（3.0 支持 3 个以上角色的指代消歧）：格式如 `Mom (softly, in a surprised tone): Wow, I didn't expect this plot at all.`
- 支持中、英、日、韩、西五种语言对白，可混用、同一视频内切换语言；输入其他语言台词会被翻译成英文。
- 可指定方言/口音：中文方言（东北话、北京话、台湾腔、粤语、四川话等）、英语口音（美式、英式、印度式等），在提示词中标注即可。

### 时长

- 3.0 单次生成 3–15 秒连续视频（灵活时长）；长镜头可在提示词中按时间点编排动作进程（官方 15 秒示例按「第 4 秒/第 8 秒/第 12 秒/最后 3 秒」分段描述镜头与动作）。

### 文字保真

- 3.0 能识别并保持原图中的文字（招牌、字幕、Logo）不位移不模糊，也能生成新的清晰文字内容。

## 官方注意事项

- 用词用句尽量简单，避免过于复杂的语言结构。
- 画面内容尽量简单，动作量要能在 5–10 秒内完成（文生/图生指南口径；3.0 已放宽到 15 秒）。
- 想要中国风/中国人物面孔，加「东方意境」「中国」「亚洲」等词更容易生成。
- 当前大模型对**数字不敏感**，数量难以保持一致（如「沙滩上 10 只小狗」）。
- 复杂物理运动目前仍难做好：球的弹跳、高空抛物轨迹等。
- 图生视频中，描述与原图严重偏离可能导致镜头切换或转场。
- 图生视频的动作要符合物理规律，最好描述图中「本就可能发生」的运动。
- 分屏玩法官方示例：`4 camera angles, representing spring, summer, autumn, and winter.`
- 避免类错误（运镜博文）：空泛运镜词、一个镜头塞多个运镜、互相矛盾的指令（如「固定镜头+快速推近+环绕」）、只写运镜忽略主体运动。
