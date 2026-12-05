<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/openvoice-wordmark-dark.svg">
    <img alt="OpenVoice" src="docs/assets/openvoice-wordmark.svg" width="420">
  </picture>
</p>

<p align="center"><b>开源语音输入法与语音精灵，Powered by vLLM-Omni。</b></p>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b></p>

OpenVoice 从语音输入法做起：在任何应用里开口说话，光标处就得到干净、带标点或已翻译的文字。在此基础上，它逐步成长为能回答问题、跟上会议、读给你听的语音精灵，而语音偏好与知识库始终留在本地。

Local First：语音偏好与知识库存在本地，不上传云端；
云端大模型按阶段可选接入，由用户自行权衡隐私与效果。

## 架构

<p align="center">
  <a href="docs/architecture-overview.zh-CN.svg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-overview-dark.zh-CN.svg">
      <img alt="OpenVoice 架构：端侧经流式连接到本地 Personal Host，Host 内为语音处理、上下文与记忆、Agent 编排三层；默认在本地 vLLM-Omni 推理，云端推理需逐阶段授权" src="docs/architecture-overview.zh-CN.svg" width="720">
    </picture>
  </a>
</p>

- **端侧**：macOS 首发（v0.1.0），Windows 与 HarmonyOS 在 v0.2.0 跟进，iOS 与 Android 后续支持。端侧负责采集音频、显示浮窗、把文字写入应用。
- **Personal Host**：运行在本机的 Agent 运行时。语音依次经过三层：语音处理（VAD、流式 ASR、说话人标注，v0.3.0 起加入 TTS）、上下文与记忆（个人词库、会话记忆、本地知识库）、Agent 编排（技能、任务规划、模型路由，以及执行前先确认的 MCP 工具）。
- **推理**：默认在本地用 vLLM-Omni 推理。云端模型可选，每个阶段需单独授权。
- **设备边界**：个人数据留在本机。只有选中的音频或文字、且只在你授权的阶段才会出端。

## 发布计划

OpenVoice 采用版本火车发布。每个小版本有一个主题：先以 `vX.Y.0-beta.N` 预发布给尝鲜用户，通过发布检查后再发正式版 `vX.Y.0`。两班火车之间用补丁版本（`vX.Y.Z`）发布修复。`main` 分支每晚构建，供贡献者使用。

| 渠道 | 版本格式 | 面向 |
| --- | --- | --- |
| `nightly` | `0.x.y-nightly.YYYYMMDD` | 贡献者 |
| `beta` | `vX.Y.0-beta.N` | 想先用上新功能的尝鲜用户 |
| `stable` | `vX.Y.Z` | 所有用户 |

```text
  v0.1.0  听      语音输入法 · macOS（Apple Silicon）
     │            语音输入 · 语气词与自我更正清理 · 实时翻译
     │            总结 · 本地知识库 · 按应用切换风格
     │            选中文字语音改写 · 本地历史 · 模型管理
     │            免手动收听 · 语音问答 · 执行前先确认的工具（MCP）
     │
  v0.2.0  会议    + Windows、HarmonyOS
     │            实时转写（麦克风 + 系统音频）· 说话人区分
     │            实时总结 · 可回溯纪要 · 会议记忆
     │            音视频文件转写 · 先征得同意
     │
  v0.3.0  说      情感化朗读：有声书、新闻、文章、邮件
     │            朗读选中内容与网页 · 断点续听
     │            定时播报 · 语音回答 · 按个人词库读准名字
     │
  v0.4.0  看      多模态输入：语音 + 屏幕、图像、视频
     │            与本地知识库融合上下文
     │            智能补全 · 实时意图识别
     │
  v1.0.0  对话    全双工打断插话 · 跨设备接力
```

每个版本都遵守同一条规则：默认全部在本机运行，云端模型按阶段可选。

### v0.1.0 · 听：语音输入法（macOS）

macOS 上的语音输入法：用说代替打字，在任何应用里都能用。

- **语音输入**：按住或切换全局快捷键，浮窗实时显示草稿，确认一次即写入光标处。如果说话时焦点切走了，文字保留在浮窗里供复制。
- **口语清理**：去掉语气词和不流畅的部分（“uh”“um”“嗯”“那个”），自我更正只保留最终说法（“周二，不对，周三”→“周三”），并自动加标点、分段。
- **实时翻译**：说一种语言，写入另一种语言。支持多语言，以中译英为首要评测方向。原文与译文并排显示，修改原文会重新翻译。
- **总结**：把一长段口述或选中的文字变成简短摘要、要点列表或通顺的书面稿。
- **本地知识库**：个人词库收录名字、术语和热词，提升识别与翻译准确度；本地的笔记和文档文件夹在本机建立索引，作为上下文。
- **按应用切换风格**：为不同应用预设风格，比如聊天随意、邮件正式、终端和代码编辑器保留原话。
- **选中文字语音改写**：选中文字后说“短一点”“正式一点”或“翻译成英文”。
- **本地历史**：可搜索的听写历史只存在本机，可一键重新写入或删除。
- **模型管理**：下载、切换、删除本地 ASR 和 LLM 模型，并查看每个阶段在哪里运行。
- **免手动收听**：不用按快捷键，语音活动检测自动找到每句话的起止，说话时实时显示文字。
- **语音问答与追问**：用语音提问，得到文字回答。会话保留上下文，可以接着追问。v0.3.0 加入 TTS 后可以用语音回答。
- **执行前先确认的工具**：OpenVoice 是 MCP 客户端。只读工具直接运行；其他工具要等你点击或说“是”才执行，不回应即视为拒绝。

平台：Apple Silicon 的 macOS。

## 文档

- `docs/product-definition.zh-CN.md` — 产品定义、目标人群、整体架构与开发路标（English: `docs/product-definition.md`）
- `docs/reference.md` — 配置 / CLI / API 参考
- `docs/integrating.md` — 作为输入法或 SDK 接入 OpenVoice
- `docs/code-standards.md` — 代码规范

## 状态

空骨架。文档目录结构参考 yetone/magpie。
