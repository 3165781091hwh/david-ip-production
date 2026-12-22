# david-ip-production

> **An agent skill that turns one character into a full visual asset set.**
> Character sheet → turnaround → key visual → stickers / posters / WeChat article components / merchandise mockups / video frames, with the character held consistent by a single identity anchor.
> Cloud model thinks, local model draws. Built and battle-tested on a low-cost laptop GPU.

**一句话**：把「一个 IP 从零到全套视觉资产」的工序，封装成一句指令就能跑的 Agent Skill，并用三视图把角色形象锁死。

山东大学新闻传播学院 王岑（指导教师） 韩苇航 王钟毓 周大炜 曾乐 赵填塬 李若荃 周丰硕 李佳悦

[![License: MIT](https://img.shields.io/badge/license-MIT-2F80ED.svg)](LICENSE)
[![Assets: CC BY-NC 4.0](https://img.shields.io/badge/assets-CC%20BY--NC%204.0-2F80ED.svg)](NOTICE.md)
[![Model: Qwen-Image 2.1](https://img.shields.io/badge/model-Qwen--Image%202.1-2F80ED.svg)](#技术架构云端负责理解本地负责生产)

> 当前为 v1.5：在 v1.4（本地生图脚本、工作流、后期叠字、标识参考图）基础上合并 v1.1 修订（默认通道、粘贴卡、验收清单、情绪字色等），修订内容见 [`CHANGELOG.md`](CHANGELOG.md)。

---

## 它解决什么问题

想做 IP 的人很多，能做出**成套**视觉资产的人很少。卡点不在审美，而在四堵墙：

| 墙 | 具体表现 |
| --- | --- |
| 技术门槛 | 会写一句提示词，但不知道三视图、参考图、局部重绘该怎么串 |
| 算力成本 | 按次计费的在线服务，一整套资产试错几十次就烧完了 |
| 角色一致性 | 换个场景、换个动作，同一角色就「不像了」 |
| 产出不稳定 | 没有审核节点，一次生成全身，返工全靠运气 |

<p align="center">
  <img src="assets/case-key-visual.webp" width="320" alt="山小路 · 主视觉（社区 IP 案例）">
</p>

目标读者是**不具备大规模 AI 或手工设计能力的个人与基层团队**：基层文旅、社区党建与活动宣传、中小学宣传栏和校园文化活动。

本 Skill 的目标很窄：**低门槛、低成本、轻量化**——必要时把生成放到本地，减轻算力成本。

## 它是什么，不是什么

**是**「工序约束」。它不给模型加能力，而是把专业交付流程变成模型必须停下来的检查点：先定资产、先出方案、先审小样、批量必须差异化、交付前逐项验收。

**不是**「生成模型」，也**不保证**消除幻觉。它降低的是流程性翻车（形象漂移、方案空转、出了才发现全组不像一个人），不是把审图这件事交出去。文字、手部、品牌元素、风格归属仍需人工逐张看；验收清单与失败回退表见 [`references/qa-checklist.md`](references/qa-checklist.md)。

## 生产流水线

```
概念确立 ──► 白底人设图 ──► 三视图 ──► 主视觉 ──┬─► 表情包
   (P-1)        (P-2)        (P-3)     (P-4)   ├─► 创意海报
                                                ├─► 公众号推文组件
                                                ├─► 文创概念图
                                                └─► 视频素材
```

**关键在于中间那一步**：三视图是一份「形象说明书」，正／侧／背把发型、配饰、配色、比例一次性钉死。此后所有产物都以三视图为参考图做图生图，而不是重新描述一遍角色——这是角色一致性能成立的原因。

`P-2 → P-3 → P-4` 严格串行，不得并行；三视图没定稿，不进下游。已有 IP 不必三件资产全齐：**最小可用锚点是三视图**。

## 五条硬规则

| 规则 | 内容 | 为什么 |
| --- | --- | --- |
| **G-1 资产锚定** | 进入下游前以三视图为最小可用锚点；白底人设图、主视觉按「新建 / 已有」与用途判断是否必需；配色与字体按主视觉推定，不单独设交付物；规格按默认规格表执行 | 没有锚点的产出无法互相对齐 |
| **G-2 三视图优先** | 除用户另有明确要求，全部下游图像／视频以三视图为参考图（两处约定例外见流程：文创平面底图、视频首帧链路） | 一致性只来自同一张锚点，不来自同一段文字 |
| **G-3 方案先行** | 每个板块的维度全部确定后才允许生成；方案、脚本、提示词本身属于交付物，不设资产门槛 | 维度没定就生成，等于用废图代替讨论 |
| **G-4 分批审核** | 方案确认 → 小样试做 → 全量生成，不得跳级；单件作品退化为「方案 → 首稿 → 定稿」；全量前按验收清单自检 | 一张小样的成本远低于十二条返工 |
| **G-5 批量多样性** | 任意两件作品至少在 2 个可变维度上不同（可变维度集由各板块声明），且不得完全相同 | 一批海报长成一张海报的十次复制，是批量生成最常见的失败 |

**优先级**：用户当前明确要求 > 本准则 > 默认规格。

## 六个产出板块

| 板块 | 生成前必须确定的维度 | 可变维度 V（G-5） | 产出特征 |
| --- | --- | --- | --- |
| 主视觉 / 角色资产 | 概念特征 · 画风与配色基调 · 主视觉表达方向 | 单件，不适用 | 全套资产的源头；规格见默认规格表 |
| 表情包 | 固定形象 · 动作神态 · 简短配字 · 字体与颜色 · 构图规范 · 数量与尺寸 | 动作神态 · 配字 | 默认 16 枚、720×720 px，构图全批统一，另附平台规格卡 |
| 海报 | 核心灵感 · 画面方案 · 主配色 · 文案层级 | 核心灵感 · 画面方案（成组时） | 先锁定三层文案，再出画面 |
| 公众号推文 | 配色方案 · 组件清单 · icon 清单 · 内容文案 | 同类型多款组件：样式结构 · 装饰元素 | 内联样式 HTML 组件 + 带「复制」按钮的本地预览页 |
| 文创 | 动作与形态 · 产品类型 · 配色方案 · 应用场景 | 产品类型 · 动作与形态 | 平面优先 / 立体进阶；先平面底图，再统一影调的实物概念图 |
| 视频 | 动作与行为 · 主题内容 · 时长 · 画幅 · 镜头运动 · 首帧来源 · 背景类型 | 动作与行为 · 主题内容 | 推荐「三视图 → 单帧首帧 → 图生视频」；可出绿幕素材 |

具体流程、维度定义、默认规格与提示词骨架在 [`references/`](references/) 里，Agent 按任务只加载需要的那一份，不预读全部产线；生成阶段另读 [`prompt-delivery.md`](references/prompt-delivery.md)（提示词、参数、导出）与 [`qa-checklist.md`](references/qa-checklist.md)（验收、回退、合规）。

## 快速开始

### 1. 放进你的 skills 目录

```bash
git clone <this-repo> david-ip-production
```

| Agent | 目标路径 |
| --- | --- |
| 通用 Agent Skills 目录 | `~/.agents/skills/david-ip-production` |
| Reasonix | `%APPDATA%\reasonix\skills\david-ip-production`（macOS/Linux：`~/.config/reasonix/skills/`） |
| Claude Code | `~/.claude/skills/david-ip-production` |
| Codex | `~/.codex/skills/david-ip-production` |

目录名保留 `david-ip-production`，与 `SKILL.md` 里的 `name` 一致；`agents/openai.yaml` 供支持该清单的运行时读取。详见 [`docs/install.md`](docs/install.md)。

### 2. 触发

```
用 david-ip-production 从零做一个社区 IP：
主题是社区食堂，风格可爱、年轻化，先出概念特征清单。
```

也可以直接用板块名起手：`做一组表情包`、`出一套推文组件`、`做文创概念图`。Skill 会先补齐该板块缺失的维度，再要你确认，然后才生成。

**首次调用**会先输出一段欢迎声明（[`docs/first-run-notice.md`](docs/first-run-notice.md)）：说明能做什么、请你畅想现实原型与形象特征、并确认用哪条生成通道（当前环境生图能力 / 本地生图 / 第三方线上模型）。声明即概念确认的开场，不会重复提问；同一次对话不会重复输出；用户只是在询问或审阅 Skill 本身时也不会输出。

### 3. 首次使用的建议顺序

1. **概念 + 人设图**：先把「这个 IP 是谁」说清楚，拿到白底正面全身图。
2. **三视图**：定稿，此后不要再改；改一次等于全组重做。
3. **主视觉**：配色与字体气质以它为准，写入 `ip-assets.md`，后续板块按需引用。
4. **再挑一个板块试水**（推荐表情包，改动成本最低）。
5. 其余板块按需延展。

## 案例：山小路

济南市历城区山大路街道的社区 IP。设计判断：**用红色建立识别锚点**，可爱、运动、年轻化的动漫风格，降低年龄、性别与理解门槛。

<table>
<tr>
<td width="50%"><img src="assets/case-turnaround.webp" alt="三视图"><br><sub>三视图 / IDENTITY ANCHOR —— 正·侧·背，形象唯一技术锚点</sub></td>
<td width="50%"><img src="assets/case-key-visual.webp" alt="主视觉"><br><sub>主视觉 / KEY VISUAL —— 建立认知，一套配色与字体气质随之落定</sub></td>
</tr>
</table>

**表情包（15 枚，同一构图规范、同一配字逻辑）**

<img src="assets/stickers.webp" alt="表情包">

**创意海报（社区公益四则：高空抛物、夜间噪音、文明养犬、垃圾分类）**

<img src="assets/posters.webp" alt="创意海报">

**公众号推文组件（左：组件库试作版；右：用这些组件排出来的文章页）**

<img src="assets/wechat-kit.webp" alt="推文组件">

**文创概念图（立牌、保温杯、徽章、亚克力、贴纸）**

<img src="assets/merch.webp" alt="文创概念图">

**视频素材与落地（绿幕素材 → 场景成片 → 实景合成）**

<table>
<tr>
<td width="19%" align="center" valign="middle"><img src="assets/video-01-green-screen.webp" alt="绿幕视频素材"><br><sub>① 绿幕素材</sub></td>
<td width="57%" align="center" valign="middle"><img src="assets/video-02-scene.webp" alt="图生视频场景成片"><br><sub>② 场景成片</sub></td>
<td width="24%" align="center" valign="middle"><img src="assets/video-03-ar.webp" alt="实景合成"><br><sub>③ 实景合成</sub></td>
</tr>
</table>

绿幕素材要求人物始终居中、除角色与必要道具外无其他元素，因此可以直接叠进实拍；需要纯 AI 镜头时，由三视图生成单帧首帧、再驱动图生视频出成片。上图最右一张即绿幕素材叠进夜景实拍、再压上对白字幕的效果——社区 IP 由此从「一张图」变成「在身边陪着走的东西」。

同一套 Skill 换一个角色（某中学的校园吉祥物）也能在一小时内跑出表情包、海报与视频素材——**资产链是通用的，换的只是三视图**。

## 技术架构：云端负责理解，本地负责生产

| | 云端语言模型 | 本地生成模型 |
| --- | --- | --- |
| 长处 | 理解需求、拆解任务、写脚本与提示词 | 直接吃本机算力，不按次计费、不外传素材 |
| 输入 | 需求 / 资料 / 约束 | 参考图 / 指令 / 工作流 |
| 输出 | 工作流、提示词、参数建议 | 可复用的 IP 资产文件 |

**主力生产模型：Qwen-Image 2.1**

- 7B 单流 DiT 视觉生成组件，文生图 / 指令编辑 / 局部重绘
- 最多 **10 张**参考图（多图参考是整套流程能跑通的基础）
- 文本编码器 Qwen3-VL-8B，64 通道 RGBA VAE（本地引擎可据此直出透明底）
- 常用稳定尺寸 1024²–1328²；Base 25 步 / Turbo 8 步 / CFG 1.0

**在低配机器上的真实账本**（RTX 5060 laptop，8GB 显存，CUDA 核心 3328，FP16 15.87 TFLOPS）：

- 1K 直出约 **40 秒**，参考图生图约 **60 秒**
- 不按次计费，成本＝设备 + 用电 + 时间；素材不出本机

**编排环境：ComfyUI**

`输入（Checkpoint / 编码器 / VAE / 参考图 / 遮罩） → 节点图（编码 → 采样 → 解码） → 输出（图像 / 视频，PNG 内嵌工作流，JSON / API 工作流）`。参数可复现、工作流可保存复用，社区成熟工作流可直接取用。

> 本地部署的边界也要说清：仍需设备、时间和学习成本，结果质量同样需要检查与迭代。它的价值在于**让试错变得可持续**，而不是让质量自动变好。

## 生成通道与交付契约

生成前按优先级确定通道：**用户已指定 > 环境自带生图能力 > 提示词交付**。

| 通道 | 何时使用 | 交付物 |
| --- | --- | --- |
| ① 环境自带生图能力（默认优先） | 当前 Agent 或对话环境自带生图 / 图生图 / 图生视频能力，且用户未指定其他途径 | 直接生成的文件 + 验收结果 + 参数记录 |
| ② 本地生图 | 用户要求在本机实际生成（如「我需要本地生图」「走 ComfyUI 出图」） | 实际生成的产物 + 参数记录 |
| ③ 第三方线上模型 | 用户指定线上平台，或当前环境无生图能力时 | 参考图说明 + 提示词 + 参数 + 验收点 |

环境是否具备生图能力由 Agent 自行探测，不反问用户；走 ① 时提示词、参考图锚定、小样审核、G-5 与验收清单照常执行。提示词骨架、参考图挂载、交付格式与导出后处理统一见 [`references/prompt-delivery.md`](references/prompt-delivery.md)。

## 非 Agent（纯粘贴）用法

网页聊天框里没有文件读取与工具调用，`SKILL.md → references/` 的按需加载会失效。`paste/` 提供同源的自包含卡片版，分两档：

**极简卡（web 端首选）**：[`paste/极简卡.md`](paste/极简卡.md) 单文件自包含（约 3.2 千字，含首次声明与六个板块要点），只保留 web 模型守得住的四条硬约束——先确认表后出提示词（单门禁）、固定锚定句、文案先锁定、固定交付模板——配「确认表 → 3 条样本 → 每批 ≤6 条」的回合脚本。用法：整段贴进聊天框 + 你的需求即可。

**完整版**：[`paste/总卡.md`](paste/总卡.md) 约 3.4 千字（三级节点、验收回退、合规、脚本矩阵、审计口令），再按需贴**一张**板块卡（[资产](paste/资产卡.md) / [表情包](paste/表情包卡.md) / [海报](paste/海报卡.md) / [推文](paste/推文卡.md) / [文创](paste/文创卡.md) / [视频](paste/视频卡.md)）。

两档共用：生图通道同样先看环境——网页平台自带生图能力且用户未指定其他途径时，直接调用该能力出图；没有则只交付提示词。资产与配色用 `【状态卡】` 文本传递，换会话时粘贴「卡片 + 状态卡」即可续聊；口令「确认 / 纠偏 / 状态卡」；无法做到的（本地 ComfyUI、打开预览页、写入文件）与维护约定见 [`paste/README.md`](paste/README.md)。

## 本地生图（可选）

Skill 不内置生成模型：默认优先调用当前环境自带的生图能力（若有且用户未指定其他途径），环境没有该能力时交付提示词与参数；只有当你明确要求在本机实际生成时，才会探测本机 ComfyUI 并使用 `scripts/comfy_run.py` 与随附 `workflows/`（详见 `docs/install.md`）。仓库不内置任何手册正文，`config.local.md`（已被 `.gitignore` 排除，改它不会与 `git pull` 冲突）同时登记 ComfyUI 地址、字体槽位与可选手册路径：

```text
# 每行一条「键=值」；值含空格或中文时无需引号；# 开头为注释
# 可写多行 MANUAL_PATH，按顺序尝试，取第一个可读的文件
MANUAL_PATH=D:/<your-path>/ComfyUI-Qwen-Image-2.1 部署与工作流手册.md
```

新建该文件并填入自己的 ComfyUI + Qwen-Image 2.1 手册路径即可，登记方式见 [`docs/install.md`](docs/install.md)。

## 仓库结构

```
david-ip-production/
├─ SKILL.md                 # 行为准则 v1.5：G-1~G-6、板块路由、生成通道、交付规范
├─ references/
│  ├─ character-assets.md   # P-1~P-4 主视觉体系、默认规格表
│  ├─ stickers.md           # E-1~E-4 表情包（提示词骨架 + 案例原文 + 平台规格卡 + 情绪字色）
│  ├─ posters.md            # H-1~H-4 海报（含文案层级与默认规格）
│  ├─ wechat-articles.md    # W-1~W-5 公众号推文组件（内联样式、icon、预览页）
│  ├─ merchandise.md        # C-1~C-4 文创（品类分层、底图、实物影调）
│  ├─ videos.md             # V-1~V-3 视频（首帧链路、绿幕规格）
│  ├─ execution.md          # X-1~X-2 跨板块执行细节（后期叠字、标识参考图）
│  ├─ prompt-delivery.md    # 生成交付契约：提示词、参考图、参数、导出
│  └─ qa-checklist.md       # 验收清单、失败回退表、字体白名单、合规复核
├─ scripts/                 # 本地生图与后期脚本（comfy_run / font_probe / overlay_text）
├─ workflows/               # Qwen-Image 2.1 Turbo 工作流（api / 界面版）
├─ prompt-specs/            # 各生成方式的提示词规范档案（G-6）
├─ agents/openai.yaml       # 运行时清单元数据
├─ assets/                  # 案例图（CC BY-NC 4.0，见 NOTICE.md）
├─ docs/
│  ├─ first-run-notice.md   # 首次调用声明
│  └─ install.md            # 安装、本地生图与字体登记
├─ paste/                   # 非 Agent 纯粘贴版：极简卡（web 首选）、总卡 + 6 张板块卡、使用说明
├─ evals/scenarios.md       # 规则执行自测场景
└─ CHANGELOG.md             # 修订记录
```

## 边界与注意

- **需要维护**：模型、工作流、平台的可用性都会变；规则也需要随实践更新。本 Skill 不保证消除幻觉。
- **形象一致性取决于三视图质量**：三视图模糊、多视角比例不一致，下游全部受影响。这一步值得多花时间。
- **生成结果必须人工审核**：中文字形、手部、文字排版、品牌元素、风格归属，逐张过；验收清单见 qa-checklist.md。
- **字体与合规**：对外发布优先使用可商用字体；党政标识、行政区划名称、机构名等须人工复核。
- **不要用于侵权 IP**：他人角色形象、注册商标、影视动漫 IP 需获得授权；本 Skill 只管工序，不管授权。

## 许可

- 代码与文档：[MIT](LICENSE)
- `assets/` 下的案例图（山小路形象及其衍生）：[CC BY-NC 4.0](NOTICE.md) —— 可署名非商用转载，不得商用或训练商用模型。

---

<sub>IP Asset Production · Field Note / 2026.10 · SWISS STYLE / WHITE GROUND / IKB ANCHOR</sub>
