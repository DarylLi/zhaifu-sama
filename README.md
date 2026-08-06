# 宅腐sama

<img width="1033" height="695" alt="企业微信截图_8428f12d-cdac-44b2-b2c7-b3d89d0cb50f" src="https://github.com/user-attachments/assets/e3fc0c07-8d74-4e93-b28d-f63a1d968775" />

体验AI虚拟播报姬的完整链路：WebGPU 3D 角色渲染、TTS 语音合成、口型同步与游戏资讯 Agent 对话，一站式整合。

<sup>让每一个二次元爱好者都能拥有自己的播报姬</sup>

**简体中文** · [Changelog](./CHANGELOG.md) · [Report Bug](https://github.com/your-name/zhaifuji-agent/issues) · [Request Feature](https://github.com/your-name/zhaifuji-agent/issues)

> [!NOTE]
> 项目目前处于早期开发阶段，欢迎提出 Issue 与改进建议。

<div align="center">

#### TOC

- [✨ 特性一览](#-特性一览)
  - [`1`. **WebGPU 3D 角色渲染**](#1-webgpu-3d-角色渲染)
  - [`2`. **TTS 语音与口型同步**](#2-tts-语音与口型同步)
  - [`3`. **Agent 对话与情绪表达**](#3-agent-对话与情绪表达)
  - [`4`. **Skill Pack 话题域**](#4-skill-pack-话题域)
  - [`5`. **中日双语播报**](#5-中日双语播报)
  - [`6`. **多模型服务支持**](#6-多模型服务支持)
- [📦 项目结构](#-项目结构)
- [⌨️ 本地开发](#️-本地开发)
- [🚀 部署](#-部署)
- [🔒 安全提示](#-安全提示)
- [🤝 参与贡献](#-参与贡献)
- [🔗 相关链接](#-相关链接)

</div>

## ✨ 特性一览

### `1`. **WebGPU 3D 角色渲染**

基于 [mika-webgpu-mmdloader](https://www.npmjs.com/package/mika-webgpu-mmdloader) 实现 WebGPU 渲染，支持 PMX / VRM 双格式模型。内置待机动作（VMD）、自动眨眼、表情 morph 控制面板，角色自然生动。

### `2`. **TTS 语音与口型同步**

基于拼音 / 五十音图生成 viseme 时间线，并按 TTS 返回音频的真实时长等比缩放，口型贴合语音的自然停顿。回复文本与语音同步出现——音频真正开始播放后聊天气泡才正式显示，避免「文字先出、声音迟到」的割裂感。

### `3`. **Agent 对话与情绪表达**

LLM 回复遵循 `[emotion:xxx]` 情绪标签协议（joy / happy / sad / surprise / anger / shy / none），解析后同步驱动角色表情 morph 与 TTS 音色微调。内置反幻觉原则：不编造具体赛事、发售日等事实数据，坦诚降级回复。

### `4`. **Skill Pack 话题域**

`acg-agent-skill-pack/` 提供 V4 规格的话题域技能库，覆盖 **19 个领域、117 个文件**：游戏（FPS / 二游 / JRPG / 主机等）、番剧、电竞、漫展、行业资讯、内容创作等。后端启动时递归加载，用于领域检索、上下文注入与工具路由。

### `5`. **中日双语播报**

聊天面板提供 **CN / JP** 一键切换：

- **JP 模式**：LLM 以日语回复，Qwen-TTS 以 `language_type: Japanese` 朗读，口型按五十音图生成
- **CN 模式**（默认）：中文回复 + 拼音口型

角色声线在中日两种语言下均有对应的音色指令。

### `6`. **多模型服务支持**

LLM 与 TTS 均可在页面「模型配置」中切换，支持 mock 降级（无密钥也能体验完整流程）：

- **DeepSeek**：默认 LLM，OpenAI 兼容协议
- **阿里云百炼 Qwen-TTS**：默认 TTS，走 DashScope 原生协议（`qwen3-tts-instruct-flash` 支持音色/情绪指令）
- **OpenAI 兼容**：任意兼容端点均可接入

## 📦 项目结构

```
zhaifuji-agent/
├── frontend/              # React + Vite 前端 (localhost:5173)
│   └── src/
│       ├── components/    # Scene（3D 场景）/ Chat / TopBar / Onboarding
│       ├── hooks/         # useWebSocketAgent（WS 事件处理）
│       └── stores/        # agentStore（Zustand 全局状态）
├── backend/               # NestJS 后端 (localhost:3001)
│   └── src/
│       ├── agent/         # Agent 核心：System Prompt、情绪解析、回复生成
│       ├── gateway/       # WebSocket 网关（/broadcast 命名空间）
│       ├── speech/        # TTS 语音合成 + viseme 时间线
│       ├── skills/        # Skill Pack 加载与话题域检索
│       ├── tools/         # Function Calling 工具注册表
│       ├── settings/      # 配置管理（.env 默认值 + config.json 持久化）
│       └── auth/          # Google OAuth
├── acg-agent-skill-pack/  # V4 话题域 Skill 库（19 域 / 117 文件）
├── models/                # 3D 模型资源（kisaki.pmx / VRM 角色）
├── actions/               # VMD 待机动作
└── start.sh               # 一键启动脚本
```

## ⌨️ 本地开发

### 1. 安装依赖

```bash
./start.sh install
# 或
npm run install:all
```

### 2. 配置 API Key

在 `backend/.env` 中填入你自己的密钥（**请勿将真实密钥提交到仓库**）：

```bash
# Google OAuth 2.0（Google Cloud Console → API 和服务 → 凭据）
GOOGLE_CLIENT_ID=<your-google-client-id>
GOOGLE_CLIENT_SECRET=<your-google-client-secret>

# DeepSeek LLM
DEEPSEEK_API_URL=https://api.deepseek.com
DEEPSEEK_API_KEY=<your-deepseek-api-key>
DEEPSEEK_API_MODEL=deepseek-v4-flash

# 阿里云百炼 Qwen TTS（走 DashScope 原生协议 qwen-native）
QWEN_API_URL=https://dashscope.aliyuncs.com
QWEN_API_KEY=<your-qwen-api-key>
QWEN_TTS_MODEL=qwen3-tts-instruct-flash
QWEN_TTS_VOICE=Bella
```

前端 `frontend/.env`（可选，用于 Google 登录）：

```bash
VITE_GOOGLE_CLIENT_ID=<your-google-client-id>
```

> [!TIP]
> 不填密钥时系统自动降级为 mock 模式（无真实语音 / LLM），仍可体验完整交互流程。
> 页面「模型配置」保存后会持久化到根目录 `config.json`，该文件包含密钥，已通过 `.gitignore` 排除。

### 3. 启动开发环境

```bash
./start.sh            # 前后端同时启动
./start.sh fe         # 仅前端 → http://localhost:5173
./start.sh be         # 仅后端 → http://localhost:3001
```

## 🚀 部署

```bash
./start.sh build      # 构建前后端
./start.sh prod       # 后端生产模式（前端 dist 需 nginx 等托管）
```

也支持 Docker，详见 `Dockerfile` 与 `DEPLOY.md`。

## 🔒 安全提示

- `.env`、`frontend/.env`、`config.json` 均含密钥，已通过 `.gitignore` 排除，请勿提交
- 若密钥曾意外泄露，请立即到对应平台轮换（DeepSeek / 阿里云百炼 / Google Cloud）

## 🤝 参与贡献

我们欢迎任何形式的贡献：提交 Issue、发起 PR、补充 Skill Pack 话题域、优化口型同步算法等。

## 🔗 相关链接

### 参考文档

- [Qwen-TTS API 参考](https://help.aliyun.com/zh/model-studio/qwen-tts-api) — 阿里云百炼语音合成
- [DeepSeek API](https://api-docs.deepseek.com/) — LLM 服务
