# ClawHub Seedance Video Generation Skill 调研

**Skill 地址**：<https://clawhub.ai/JackyCSer/seedance-video-generation>

---

## 一、ClawHub 与 OpenClaw Skill 调用方式

### 1.1 什么是 ClawHub

ClawHub 是 **OpenClaw** 的官方技能市场（类似“应用商店”），用于发现、安装、分享 Skill。OpenClaw 是 AI Agent 平台，Skill 是给 Agent 增加能力的扩展（如：网页搜索、画图、生视频等）。

- 官网：<https://clawhub.ai>
- 文档：<https://docs.openclaw.ai/tools/clawhub>、<https://openclawdoc.com/docs/skills/clawhub/>
- 概念说明：<https://learnopenclaw.com/core-concepts/skills/>

### 1.2 Skill 的“调用”本质

Skill **不是**一个对你直接开放的 HTTP API，而是：

- 安装到 **OpenClaw 工作区** 后，会在 Agent 里注册为一组 **工具（tools）**；
- 用户通过 **自然语言对话** 与 Agent 交互，Agent 在合适时机 **内部调用** 这些工具；
- 因此“调用方式”= **通过 OpenClaw 对话（或接入的飞书等渠道）触发**，而不是你从前端直接 `POST` 到某个 skill 的 URL。

### 1.3 安装与管理命令

| 操作     | 方式 |
|----------|------|
| 搜索     | `openclaw skill search "video generation"` 或 `clawhub search "..."` |
| 安装     | `/skills install @JackyCSer/seedance-video-generation` 或通过聊天：“帮我通过 clawhub 安装：https://clawhub.ai/JackyCSer/seedance-video-generation” |
| 更新     | `/skills update @JackyCSer/seedance-video-generation` 或 `clawhub update seedance-video-generation` |
| 移除     | `/skills remove @JackyCSer/seedance-video-generation` 或 `clawhub uninstall seedance-video-generation` |
| 列出已安装 | `clawhub list` |

安装后，Skill 会出现在工作区的 `skills/` 目录，并在 `openclaw.json` 中注册；配置（如 API Key）也写在该配置里。

### 1.4 Skill 的配置方式

Skill 如需调用外部服务，通常通过 **环境变量** 或 **openclaw.json 中的 config** 传入，例如：

```json
{
  "skills": {
    "@JackyCSer/seedance-video-generation": {
      "enabled": true,
      "config": {
        "apiKey": "${ARK_API_KEY}"
      }
    }
  }
}
```

Seedance 相关 Skill 使用 **火山方舟（Volcano Ark）** 时，需要配置 **ARK_API_KEY**（在火山引擎/方舟获取）。

---

## 二、JackyCSer/seedance-video-generation 功能与调用方式

### 2.1 功能概览

该 Skill 将 **字节 Seedance 视频生成** 能力接入 OpenClaw，支持：

- **文生视频**（text-to-video）
- **图生视频**（image-to-video）
- 与飞书等渠道集成后，可在 **飞书聊天里直接说“生成一段 xxx 视频”** 触发

（参考：[飞书聊天直接生视频！OpenClaw × Seedance Skill](https://juejin.cn/post/7605941424543596586)）

### 2.2 实际“调用”的几种方式

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| **1. OpenClaw 对话** | 在 OpenClaw 的聊天界面用自然语言描述需求，Agent 内部调用该 Skill 的工具 | 本地/自建 OpenClaw、开发调试 |
| **2. 飞书聊天** | 部署 OpenClaw + 飞书插件，在飞书里 @ 机器人并说“生成视频…” | 企业内飞书用户、无前端开发 |
| **3. 火山方舟 API 直连** | 不经过该 Skill，你的前端/服务端直接调火山引擎/BytePlus 的 Seedance API | 自己的产品前端、需要完全可控的请求参数与计费 |

### 2.3 通过 OpenClaw + 飞书“调用”的流程（简述）

1. **部署 OpenClaw**  
   - 可用火山引擎一键部署；在高级配置里配置方舟 Coding Plan 与 **ARK_API_KEY**。

2. **配置飞书机器人**  
   - 在 [飞书开放平台](https://open.feishu.cn/app) 创建应用、开通机器人；  
   - 权限中勾选 im、消息收发等；  
   - 事件订阅选择 **长连接**，订阅 `im.message.receive_v1`；  
   - 获取 **App ID**、**App Secret**。

3. **安装 Feishu 插件并连接**  
   - `openclaw plugins install @openclaw/feishu`  
   - 通过 `openclaw gateway` / `openclaw onboard` 或 `openclaw channels add` 填入飞书凭证并连接。

4. **安装 Seedance Skill**  
   - 先安装 ClawHub 相关能力；  
   - 在 OpenClaw 聊天中说：“帮我通过 clawhub 安装一下这个 skill：https://clawhub.ai/JackyCSer/seedance-video-generation”。

5. **在飞书中使用**  
   - 用户在有机器人的群里或单聊里 @ 机器人，输入自然语言，例如：“根据这张图生成一段 5 秒的视频，要有配乐”；  
   - OpenClaw Agent 理解意图后，内部调用 Seedance Skill 的工具，完成生成并返回结果（如视频链接或文件）。

这里 **“功能调用”= 用户发消息 → OpenClaw 理解 → Agent 选择并执行 Skill 工具**，没有对外的、独立的 Skill HTTP API。

---

## 三、与你前端的结合方式

你的项目是「即梦 Seedance 前端网页」，若希望**在网页里实现和 ClawHub 上 Seedance Skill 类似的能力**，有两种思路：

### 3.1 方案 A：不直接用该 Skill，前端调 Seedance 官方/开放 API

- **思路**：你的后端或前端（若允许）直接调用 **火山引擎 / BytePlus 的 Seedance 2.0 API**（或即梦开放出来的 API）。  
- **和 ClawHub 的关系**：ClawHub 上的 Skill 只是 OpenClaw Agent 里的一种调用方式；你的网页不必经过 OpenClaw，只要拿到 Seedance 的 API Key 和接口文档即可。  
- **优点**：流程、参数、计费完全可控，和你现有的「体验视频生成」前端表单（提示词、比例、时长、条数等）可一一对应。  
- **注意**：Seedance 2.0 正式 API 开放时间与计费以火山引擎/官方公告为准。

### 3.2 方案 B：通过 OpenClaw Agent 间接“调用”（对话式）

- **思路**：不给你自己的前端单独开一个“调 Skill”的 HTTP 接口，而是让用户通过 **OpenClaw 对话** 或 **飞书里的 OpenClaw 机器人** 来生成视频；前端只做引导（例如：“在飞书里 @xxx 机器人，说‘生成视频’即可”）。  
- **适用**：偏内部工具、飞书办公场景，不需要在你自己网页里嵌“一键生成”按钮时可用。

### 3.3 小结：功能如何调用

- **在 ClawHub/OpenClaw 体系内**：  
  - Skill 的调用方式 = **安装到 OpenClaw → 通过对话（或飞书等已接入的渠道）用自然语言触发**，由 Agent 内部调用 Skill 注册的工具，**没有单独的 Skill REST API**。  

- **在你自己的前端/产品里**：  
  - 若要在网页里实现“上传素材 + 填参数 → 生成视频”，应走 **方案 A**：对接 Seedance 的官方/开放 API（火山引擎等），而不是去“调 ClawHub 的 skill 接口”（不存在这样的公开接口）。  
  - 现有 `index.html` 里的表单（提示词、比例、时长、条数、输出声音等）可以和后端封装好的 Seedance API 调用一一对应，由后端携带 API Key 请求火山引擎即可。

---

## 四、参考链接

| 资源 | 链接 |
|------|------|
| 本 Skill 页面 | https://clawhub.ai/JackyCSer/seedance-video-generation |
| OpenClaw Skills 概念 | https://learnopenclaw.com/core-concepts/skills/ |
| ClawHub 文档 | https://openclawdoc.com/docs/skills/clawhub/ |
| OpenClaw Hub 最佳实践 | https://openclaw-hub.org/openclaw-hub-best-practices.html |
| 飞书 + OpenClaw | https://open-claw.bot/docs/channels/feishu/ |
| 飞书 + Seedance 集成介绍 | https://juejin.cn/post/7605941424543596586 |

---

*文档根据公开资料与 ClawHub/OpenClaw 文档整理，具体以官方最新说明为准。*
