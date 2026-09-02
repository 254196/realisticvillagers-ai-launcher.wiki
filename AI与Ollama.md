# 配置模型驱动的对话

运行默认本地端点、实现 HTTP 响应契约、限制并发请求，并排查缓慢或不可用的模型。

[返回首页](Home) · [玩家指南](玩家指南) · [服主安装](服主安装)

## 在服务器主机上运行 Ollama

- 在服务器主机上安装 Ollama，或安装在受服务器防火墙保护的 AI 主机上。
- 运行 `G:\AI模型\AI启动器\启动 RealisticVillagersAI.cmd`。它会检查本地运行库、仅绑定 `127.0.0.1:11434`、避免重复启动，并在下载缺失模型前询问。
- 若不使用启动器，请自行运行 `ollama pull qwen3.5:9b`，并让 Ollama 保持运行。
- 在服务器中运行 `/rvai status` 检查插件连接。

```
api:
  enabled: true
  endpoint: http://127.0.0.1:11434/v1/chat/completions
  model: qwen3.5:9b
  key: ollama
  key-environment: RV_AI_API_KEY
  timeout-seconds: 120
```

`key: ollama` 是本地兼容值，不是秘密。软件包不包含 Ollama 或模型权重。

### 下载 RealisticVillagersAI 模型
从 [GitHub Releases：RealisticVillagersAI Models 1.7.3](https://github.com/254196/realisticvillagers-ai-launcher/releases/tag/v1.7.3-ai-models) 下载对应语言的全部分卷：

- `AI-Model-zhCN.7z.001` 至 `.004`：中文模型包。
- `AI-Model-enUS.7z.001` 至 `.004`：英文模型包。
同一语言的四个分卷必须放在同一目录，再使用 7-Zip 从 `.001` 开始解压。不要混用中英文分卷，也不要把分卷重命名。

## 响应格式与强制规则

本附加组件向 OpenAI 兼容的 `chat/completions` 端点发送请求。响应必须具有以下结构：

```
{
  "reply": "Villager response",
  "emotion": "平静",
  "affinity_delta": 0,
  "trust_delta": 0,
  "love_delta": 0
}
```

情绪值必须是以下简体中文标识符之一：平静、开心、好奇、担忧、悲伤、生气、害怕、害羞、尴尬或嫉妒。三个关系增量必须是 −2…2 / −1…1 / −1…1 范围内的整数。插件会在无效类型、畸形 JSON、越界值、空回复和拒绝结构到达关系数据前将其拒绝。模型回复不能把表白、背叛、伴侣切换或出生标记为成功，也不能自称 AI、模型、ChatGPT、OpenAI、Ollama、Qwen 或支持助手；当被问及身份时，回复必须保持村民角色。编程、代码、插件开发、API 和服务器运维问题均视为世界观外内容。

从 `RV_AI_API_KEY` 读取 API 密钥。不要把真实密钥放入公共文档、截图或共享配置。

## 使用第三方端点（可选）

Ollama 是可选的。任何实现兼容 `chat/completions` 端点的提供商均可使用。设置其完整 URL 和模型 ID，并通过服务器进程环境传入密钥：

```
api:
  enabled: true
  endpoint: "https://provider.example/v1/chat/completions"
  model: "provider-model-id"
  key: ""
  key-environment: "RV_AI_API_KEY"
  timeout-seconds: 120
```

在服务器启动前设置 `RV_AI_API_KEY`。不要在配置、截图或 Wiki 中公开密钥。模型名称、计费、限制和结构化输出兼容性取决于提供商。

## 调优一台或多台服务器

纯 CPU 推理可用，但延迟取决于模型、并发数和队列深度。对于付费或多服务器部署，建议使用专用 NVIDIA GPU；8 GB 显存适合中小模型，16 GB 或更多可改善质量和延迟。默认模型约占 6.6 GB 磁盘空间。一台物理机可通过一个 Ollama 进程服务多个 Minecraft 服务器。

无 GPU 时，在双路 E5-2667 v3 / 96 GB 主机上请从保守配置开始：

```
OLLAMA_MAX_LOADED_MODELS=1
OLLAMA_NUM_PARALLEL=1
OLLAMA_MAX_QUEUE=16
```

插件初始配置为一个并发请求和长度 16 的队列。每名玩家只能有一个活动请求。更改工作线程池大小需要完整重启；`/rvai reload` 不会重建线程池。

这些数值只是起点，并非容量保证。请在所有 Minecraft 服务器运行时测量响应时间和总内存。

## 诊断超时

- 从 Minecraft 主机检查 Ollama 进程和已配置端点是否可达。
- 检查配置的模型是否已拉取并加载。
- 检查 CPU 饱和度、可用内存和队列深度。
- 若 Ollama 在另一台机器上运行，请检查两台主机之间的防火墙。
- 不要将未经身份验证的 Ollama 端口暴露到公共互联网。
- 阅读插件警告并运行 `/rvai status`。
端点不可用时，插件仍保持启用，本地关系功能继续工作。只有对话会使用安全回退。
