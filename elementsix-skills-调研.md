# elementsix-skills 开源 Skill 搭建与调用方式调研

**仓库**：<https://github.com/elementsix/elementsix-skills>  
**用途**：Claude Code 的 Skill，把用户想法一步步引导成即梦 Seedance 2.0 的专业分镜提示词（不直接生成视频，只生成可在即梦使用的文案）。

---

## 一、整体定位

- **运行环境**：**Claude Code**（[claude.ai/code](https://claude.ai/code)），不是 Cursor，也不是 OpenClaw。
- **Skill 形态**：本质是一份 **「何时触发 + 怎么做」的说明文档**（主要是 `SKILL.md`），由 Claude Code 在用户输入对应**斜杠命令**时加载，AI 按文档里的步骤和模板与用户对话、产出提示词。
- **不做什么**：不调用 Seedance API、不生成视频，只产出**可直接复制到即梦使用的分镜提示词**。

---

## 二、仓库结构（如何搭建）

### 2.1 目录与文件

```
elementsix-skills/
├── .claude-plugin/
│   └── marketplace.json          # 插件/市场配置，声明有哪些 skill、从哪加载
├── README.md
├── README_CN.md
└── skills/
    └── seedance-storyboard/       # 单个 skill 的根目录
        ├── SKILL.md              # 核心：元数据 + 完整引导逻辑与模板
        ├── README.md             # 使用说明（给人看）
        ├── quick-reference.md    # 速查卡（镜头、氛围、@ 语法等）
        ├── templates/
        │   └── storyboard-template.md   # 6 套分镜模板
        └── examples/
            └── example-prompts.md       # 10 个完整示例
```

### 2.2 核心 1：`.claude-plugin/marketplace.json`

用来把「一个 GitHub 仓库」登记成 Claude Code 的 **Marketplace**，并声明里面有哪些可安装的 skill。

```json
{
  "name": "elementsix-skills",
  "description": "ElementSix的Claude Code Skills合集",
  "version": "1.0.0",
  "owner": { "name": "elementsix", "email": "elementsixsoft@gmail.com" },
  "plugins": [
    {
      "name": "seedance-storyboard",
      "description": "将任何想法转换成即梦 Seedance 2.0 专业分镜提示词",
      "version": "1.1.0",
      "source": "./",
      "strict": false,
      "skills": [
        "./skills/seedance-storyboard"
      ]
    }
  ]
}
```

含义简要说明：

- `plugins[].name`：对外显示的名字，也会用来生成斜杠命令（如 `/seedance-storyboard`）。
- `plugins[].skills`：该 plugin 包含的 skill 路径列表（相对 `source`），每个路径是一个包含 `SKILL.md` 的目录。

这样，用户「添加 Marketplace + 安装 Plugin」后，Claude Code 就知道去 `skills/seedance-storyboard` 找 `SKILL.md` 并在用户输入 `/seedance-storyboard` 时使用。

### 2.3 核心 2：`skills/seedance-storyboard/SKILL.md`

这是 **Skill 的全部逻辑**，分两块：

**1）YAML 头（元数据）**

```yaml
---
name: seedance-storyboard
description: 将任何想法转换成即梦 Seedance 2.0 专业分镜提示词。当用户想要生成视频、制作短视频、创作分镜、使用 Seedance/即梦/剪映 AI 视频时调用。
disable-model-invocation: false
---
```

- `name`：与命令对应（如 `/seedance-storyboard`）。
- `description`：**何时调用**——当用户意图是「生成视频、制作短视频、创作分镜、用 Seedance/即梦/剪映 AI 视频」时，可触发该 skill。
- `disable-model-invocation`：是否禁用模型调用（这里不禁用）。

**2）Markdown 正文（「怎么做」的完整说明）**

- Seedance 2.0 能力与限制（输入类型、数量、大小、@ 语法、首尾帧/全能参考等）。
- **分步引导流程**：  
  第一步理解想法 → 第二步深挖细节（叙事、风格、镜头、动作、声音）→ 第三步建分镜结构 → 第四步按模板生成提示词 → 第五步优化与建议。
- 提示词结构模板、书写原则、时间轴示例。
- 高级用法：首帧+视频动作、视频延长、多视频融合、参考视频声音、连续动作、角色替换、运镜复刻等，并配有示例。
- 实战案例（希区柯克变焦、角色一致性、视频延长、特效复刻、商业广告、多场景转场等）。
- 特殊场景处理、输出格式要求、平台限制与使用建议。

也就是说：**搭建方式 = 写一份「何时用 + 怎么一步步问、怎么生成提示词」的 SKILL.md，再在 marketplace.json 里把这个 skill 目录挂上去。**

### 2.4 辅助材料（可选但推荐）

- **README.md**：给人看的安装方式、示例、即梦入口与限制。
- **quick-reference.md**：镜头运动、氛围词、@ 语法、常见场景写法等，方便 AI 或用户快速查。
- **templates/storyboard-template.md**：6 类分镜模板（叙事、产品、角色动作、风景、延长、编辑），SKILL 里会引用这类结构。
- **examples/example-prompts.md**：完整示例，供 AI 模仿风格和结构。

---

## 三、如何「调用」

在 Claude Code 里，**调用 = 用户输入斜杠命令**，没有 HTTP API 或 SDK。

### 3.1 安装（一次性）

```bash
# 1. 把该仓库加为 Marketplace（仓库 URL 或 elementsix/elementsix-skills）
/plugin marketplace add elementsix/elementsix-skills

# 2. 安装名为 seedance-storyboard 的 plugin（会拉取上面配置里的 skill）
/plugin install seedance-storyboard@elementsix-skills

# 3. 退出并重新进入 Claude Code，使 /seedance-storyboard 命令生效
```

### 3.2 使用（日常调用）

用户输入：

```text
/seedance-storyboard
```

随后 Claude 会按 `SKILL.md` 里的流程：

1. 理解想法（故事、时长、有无参考素材）
2. 深挖细节（风格、镜头、动作、声音）
3. 构建分镜（按时间轴拆镜头）
4. 生成符合 Seedance 2.0 语法的分镜提示词（含 @素材名 等）
5. 给优化建议与素材建议

**「调用」的实质**：斜杠命令 → Claude Code 加载对应 `SKILL.md` 作为上下文 → 模型按其中步骤与用户多轮对话，最后输出可复制到即梦使用的提示词。

### 3.3 更新

在 Claude Code 里打开插件面板，找到 `elementsix-skills` Marketplace，选择「Update marketplace」或开启「Enable auto-update」。

---

## 四、和 Cursor / 你项目的关系

| 项目 | 说明 |
|------|------|
| **Cursor** | Cursor 用的是自己的 Skill 体系（如 `.cursor/skills/` 下的 SKILL.md），和 Claude Code 的 plugin/skill **不通用**。不能直接把 elementsix 的 skill 「装进 Cursor」，但可以**借鉴其结构和文案**，在 Cursor 里写一份「Seedance 分镜提示词规范」的 SKILL.md，供 Cursor 的 AI 在写提示词时参考。 |
| **你的即梦前端项目** | 该 skill 只产出**文本提示词**，不调 API、不生成视频。你的前端若要对即梦/Seedance 做「上传素材 + 参数 → 生成视频」，需要后端接 **Seedance 官方/开放 API**；可以把 elementsix 的 `SKILL.md` 或 `quick-reference.md` 里的**提示词结构和 @ 语法**整理成你前端的「提示词书写说明」或占位示例，提升用户写 prompt 的质量。 |

---

## 五、总结表

| 维度 | 内容 |
|------|------|
| **是什么** | Claude Code 的「分镜提示词生成」Skill，基于 SKILL.md 的引导式对话。 |
| **搭建方式** | 1）在 `skills/<skill-name>/` 下写 `SKILL.md`（YAML 头 + 步骤与模板）；2）在 `.claude-plugin/marketplace.json` 里声明 plugin 和 skills 路径。 |
| **调用方式** | 在 Claude Code 中：先 marketplace add + plugin install，再输入 `/seedance-storyboard` 即可；无对外 API。 |
| **可否给 Cursor/前端用** | 不能直接装进 Cursor；可把其提示词规则与模板摘到 Cursor skill 或前端说明里复用。 |

---

## 六、企业内部复现该 Skill 能力的大致流程

「复现能力」= 让内部用户也能：**通过引导式对话，从想法得到可直接用于即梦/Seedance 的专业分镜提示词**。下面按两种常见形态分别说明。

### 6.1 能力拆解（要复现什么）

| 能力项 | 说明 |
|--------|------|
| 领域知识 | Seedance 2.0 的输入规格（图/视频/音频数量、格式、@ 语法）、首尾帧 vs 全能参考、平台限制（如写实人脸） |
| 引导流程 | 理解想法 → 深挖细节（叙事/风格/镜头/动作/声音）→ 建分镜时间轴 → 按模板生成提示词 → 优化建议 |
| 输出物 | 可直接复制到即梦使用的分镜提示词（含时间轴、镜头语言、@素材名） |
| 模板与案例 | 多类分镜模板（叙事/产品/角色/风景/延长/编辑）+ 若干完整示例，供模仿 |

---

### 6.2 路径 A：在现有 AI 对话产品里「挂一份 Skill 文档」（最快）

**适用**：企业已有 Claude Code、Cursor、企业版 ChatGPT、豆包、通义等「能加载自定义说明/系统提示」的对话或编程助手。

**大致流程**：

1. **获取并整理「技能说明书」**
   - 从 [elementsix/elementsix-skills](https://github.com/elementsix/elementsix-skills) 拉取或复制 `skills/seedance-storyboard/` 下内容（核心是 `SKILL.md`，建议带上 `quick-reference.md`、`templates/`、`examples/`）。
   - 按内部规范做一次审阅：可删减与公司无关的示例、补充内部即梦/Seedance 入口链接、合规与敏感词要求等，形成**内部版 SKILL.md**。

2. **接入到具体产品**
   - **Claude Code**：在内网或私有部署的 Claude Code 中，建一个内部 Marketplace 或直接把 `skills/seedance-storyboard` 放到约定目录，在 `marketplace.json` 里登记；用户通过 `/seedance-storyboard` 或等价命令触发。
   - **Cursor**：在 `.cursor/skills/` 下新增一份 SKILL.md（可沿用同一套「何时用 + 怎么做」的正文），不一定要 marketplace；通过 Cursor 的 skill 机制在写提示词、写脚本时被引用。
   - **其他对话/编程助手**：把内部版 SKILL.md 作为「系统提示 / 自定义指令 / 知识库文档」的一部分，并配置触发词（如「分镜」「Seedance」「即梦提示词」），让模型在用户提到时按该文档执行引导。

3. **发布与推广**
   - 内部文档写明：在哪个环境、输入什么命令/关键词可进入「Seedance 分镜引导」。
   - 可选：把 `quick-reference.md` 做成内网页面或 Notion/飞书文档，方便用户自查 @ 语法和镜头用语。

**产出**：内部用户在同一套 AI 产品里，通过固定命令或关键词，获得与 elementsix skill 同款的「多轮引导 → 输出分镜提示词」能力。

---

### 6.3 路径 B：做成独立内部应用（网页 / 机器人 / API）

**适用**：希望有独立入口、可统计使用、或与内部即梦/视频工作流深度打通。

**大致流程**：

1. **需求与形态定稿**
   - 确定形态：**纯引导对话（聊天机器人）** 还是 **表单 + 对话混合**（例如先选模板/时长，再对话补全细节）。
   - 确定对接方：仅输出提示词文案，还是需要和内部即梦/Seedance API、工单系统、素材库等对接（后续扩展）。

2. **知识结构化（把 Skill 内容变成可被程序用）**
   - 将 elementsix 的 `SKILL.md` 拆成可复用模块，例如：
     - **步骤与问题列表**：每一步问什么、可选分支（风格/镜头/声音等）。
     - **提示词模板**：按类型（叙事/产品/延长/编辑等）的填空模板，变量如 `[风格]`、`[时长]`、`[0-3秒描述]` 等。
     - **规则与限制**：输入规格、@ 语法、平台限制，用于校验与提示。
   - 可把 `quick-reference.md`、`templates/`、`examples/` 转成 JSON/YAML 或存进数据库/配置，供前端或 Bot 调用。

3. **实现引导与生成逻辑**
   - **若用大模型驱动对话**：  
     - 系统提示中注入上述「步骤 + 模板 + 规则」的说明（即把 SKILL.md 的精简版或结构化版写进 system prompt）。  
     - 每轮用户回复后，由模型判断当前处于哪一步、下一句问什么、是否可生成提示词；生成时按模板填空并校验 @ 语法与基本规格。
   - **若用表单/流程引擎**：  
     - 用多步表单收集：故事概要、时长、比例、风格、镜头偏好、是否有参考素材等；最后一步用模板 + 规则拼出提示词，或再调一次模型做润色。

4. **前端/通道与发布**
   - **网页**：多轮对话界面或分步表单页，最后展示/复制提示词；可带「复制」「发送到即梦」等按钮。
   - **机器人**：飞书/企微/钉钉 Bot，同上逻辑，在群聊或私聊中完成引导并输出提示词。
   - **API**：若需被其他系统调用，可封装为「提交当前上下文 → 返回下一句引导或最终提示词」的接口。

5. **运维与迭代**
   - 配置、模板、示例放在配置或 CMS 中，便于运营/产研迭代，无需改代码即可微调话术与模板。
   - 收集「生成后是否被采用、是否在即梦生成成功」等反馈，用于优化提示词模板和引导问题。

**产出**：企业内部独有的一条「分镜提示词生成」链路（网页/机器人/API），能力对齐 elementsix skill，形态和集成方式按企业需求定制。

---

### 6.4 流程对照小结

| 步骤 | 路径 A（挂到现有 AI 产品） | 路径 B（独立应用） |
|------|----------------------------|--------------------|
| 1 | 获取并整理 SKILL.md + 辅助材料为内部版 | 定形态（对话 / 表单 / API）与对接范围 |
| 2 | 在 Claude Code / Cursor / 其他助手中配置加载方式与触发方式 | 把 SKILL 内容结构化（步骤、模板、规则） |
| 3 | 内部文档 + 触发词/命令发布 | 实现引导与生成逻辑（模型驱动或表单+模板） |
| 4 | 可选：内网速查页（quick-reference） | 开发前端/机器人/API，上线与推广 |
| 5 | — | 配置化运维，按反馈迭代模板与话术 |

**共同前提**：能访问并合规使用 elementsix 开源内容（MIT），并有一份与当前即梦/Seedance 能力一致的「规格与限制」说明（可从官方或内部文档同步，并写进内部版 SKILL 或配置）。

---

## 七、路径 B 网页形态：部署到企业服务端、能“调用/实现”Skill 的框架

路径 B 下，**「能调用 skill」** 的含义是：服务端有一个**可部署的运行时**，能把「分镜引导 + 提示词生成」这套逻辑跑起来，并通过 **API 或网页** 对外提供多轮对话或表单结果。下面是可以部署在企业服务端的常见框架/平台，以及它们如何承载“skill 能力”。

---

### 7.1 框架/平台概览

| 框架/平台 | 类型 | 部署方式 | “Skill”如何承载 | 网页形态 |
|-----------|------|----------|----------------|-----------|
| **Dify** | 开源 LLM 应用平台 | Docker / 源码自建 | 知识库 + Agent/工作流；把 SKILL.md 当知识库或写进 Agent 系统提示 | 自带 Chat UI；你的网页调其 API 做对话或运行工作流 |
| **FastGPT** | 开源 AI Agent 平台 | Docker / K8s / 本地 | 知识库 + 对话应用；SKILL 内容进知识库或应用提示词 | 自带对话页；你的网页调其 API |
| **Coze（扣子）** | 商用 + 私有化版 | 私有化部署（社区版） | 机器人 + 知识库 + 工作流；SKILL 当知识库或人设/指令 | 自带对话；通过 API/发布渠道对接你的网页 |
| **Langflow** | 开源可视化编排 | Docker / 本地 | 用组件搭“引导流程”；SKILL 拆成 Prompt 节点 + 条件分支 | 自带简单 UI；可暴露 API 供你的前端调用 |
| **自建后端 + LLM API** | 通用 Web 框架 | 任意（K8s/VM/内网） | 代码里写死或配置化“步骤+模板”；SKILL 当 system prompt 或模板库 | 你的前端调自建 API（REST/WebSocket） |

以上都支持**部署在企业自己的服务器/内网**，并以**网页或 API** 形式对外提供“分镜引导”能力。

---

### 7.2 各框架如何“调用”Skill 能力（路径 B 网页）

- **Dify**  
  - **承载**：建一个 **Agent** 或 **Chatflow**，把 Seedance 分镜的步骤与规则写进「系统提示」或上传到 **知识库**（如 SKILL.md、quick-reference、templates 拆成文档）。  
  - **调用**：你的网页前端通过 **Dify 开放 API**（[Dify API 文档](https://docs.dify.ai)）发起「创建会话 → 发送消息 → 取回复」；或调用已发布的 **工作流 Run** 接口，传入当前轮次状态，拿下一句引导或最终提示词。  
  - **网页**：可用 Dify 自带嵌入 Chat，或完全用自己的前端只调 API。

- **FastGPT**  
  - **承载**：建一个 **应用**，把 SKILL 内容放进 **知识库** 或应用的 **系统提示/开场白**，用多轮对话让模型按步骤引导。  
  - **调用**：通过 **FastGPT API**（[FastGPT 文档](https://doc.fastgpt.io)）做对话式请求，或对接其「工作流」接口。  
  - **网页**：自带对话界面可嵌入；或你的表单/对话页只调 API，自行渲染。

- **Coze（扣子）**  
  - **承载**：在机器人里配置 **人设/指令**（把 SKILL 的引导步骤写进去），或挂 **知识库**（上传 SKILL 与模板）。私有化部署后数据留在内网。  
  - **调用**：通过 **Coze 开放 API**（[扣子 API 文档](https://www.coze.cn/open/docs)）发消息、取回复。  
  - **网页**：你的前端作为“客户端”调 Coze API，或使用 Coze 提供的嵌入对话组件。

- **Langflow**  
  - **承载**：用可视化流把「多步引导」做成流程：例如“用户输入 → LLM（带 SKILL 系统提示）→ 判断步骤 → 下一问/生成提示词”等节点。  
  - **调用**：Langflow 暴露 **API**（如 flow 的 run 接口），你的网页发当前轮次输入，拿输出。  
  - **网页**：通常是你自己的前端调该 API，Langflow 主要做编排与执行。

- **自建后端（如 FastAPI/Express + OpenAI/Claude/国产模型 API）**  
  - **承载**：在代码或配置里实现“步骤 + 模板 + 规则”（来自 SKILL.md），每轮请求把会话历史 + 当前步骤传给 LLM，system prompt 里注入对应说明。  
  - **调用**：你自己定义 REST 或 WebSocket 接口（如 `/api/chat`、`/api/next-step`），前端只调自己的服务。  
  - **网页**：完全自有的前端（表单 + 对话区），与自建 API 对接。

---

### 7.3 路径 B 网页形态的通用流程（与框架无关）

1. **企业内网/服务器** 部署上述某一类运行时（Dify / FastGPT / Coze 私有化 / Langflow / 自建）。  
2. 将 **Seedance 分镜 Skill 能力** 注入该运行时（知识库 + 系统提示 / 工作流 / 机器人指令 / 自建模板与步骤）。  
3. **你的网页**：  
   - 要么只做**对话界面**，通过 API 与上述运行时做多轮对话；  
   - 要么做**表单 + 对话混合**，表单收集部分字段后，再调运行时做补充对话或直接生成提示词。  
4. 用户在企业内网打开该网页，完成引导后获得**分镜提示词**（复制或通过接口回写到你的系统）。

**总结**：部署到企业服务端、能以网页形式“调用 skill”的，不是某一家专属协议，而是**一类可自部署的、能跑“引导式对话 + 提示词生成”的框架或自建服务**；Skill 的“调用”= 用这些框架的 **API（或嵌入 UI）** 驱动多轮对话或工作流，其中**能力内容来自 SKILL.md 与配套模板**。

---

*以上根据 [elementsix/elementsix-skills](https://github.com/elementsix/elementsix-skills) 仓库与 Dify、FastGPT、Coze、Langflow 等公开文档整理。*
