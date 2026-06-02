<!--
  🚀 Claude Code 零成本接入指南
  用 DeepSeek API 免费驱动 Claude Code，无需付费订阅
-->
<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-v2.1.159-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/DeepSeek-API-4D6BFE?style=for-the-badge&logo=deepseek&logoColor=white" alt="DeepSeek">
  <img src="https://img.shields.io/badge/QClaw-Agent-FF4D4F?style=for-the-badge&logo=qq&logoColor=white" alt="QClaw">
  <img src="https://img.shields.io/badge/完全免费-零成本-success?style=for-the-badge&logo=github" alt="免费">
  <img src="https://img.shields.io/badge/Windows-支持-blue?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/macOS-支持-silver?style=for-the-badge&logo=apple&logoColor=white" alt="macOS">
</p>

<h1 align="center">🤖 Claude Code 零成本接入指南</h1>
<p align="center"><strong>用 DeepSeek API 免费驱动最强 AI 编程助手，告别每月 $200 订阅费</strong></p>

<p align="center">
  <a href="#-为什么选择这个方案"><b>为什么？</b></a> &bull;
  <a href="#-快速开始"><b>快速开始</b></a> &bull;
  <a href="#-常见问题"><b>FAQ</b></a> &bull;
  <a href="#-贡献"><b>贡献</b></a>
</p>

---

## 📖 这是什么？

**Claude Code** 是 Anthropic 推出的 AI 编程助手，能在终端里读懂你的整个代码库，跨文件编辑、运行命令、修复 Bug——但需要付费订阅（$20/月 Pro 或 $200/月 Max）才能畅用。

本教程教你用 **DeepSeek API + CCSwitch** 绕过付费墙，**零成本 / 极低成本** 使用 Claude Code 的全部能力。DeepSeek 新用户赠送 500 万 tokens，够你白嫖好一阵子了！

> 🎯 **一句话：用 DeepSeek 的免费 API 额度，驱动原汁原味的 Claude Code 体验。**

---

## 🚀 快速开始

| 步骤 | 内容 | 时间 |
|:---:|------|:---:|
| ① | [下载 QClaw](#①-下载-qclaw) | 2 min |
| ② | [安装 Claude Code](#②-安装-claude-code) | 1 min |
| ③ | [下载 CCSwitch](#③-下载-ccswitch) | 1 min |
| ④ | [获取 DeepSeek API Key](#④-获取-deepseek-api-key) | 2 min |
| ⑤ | [配置 API 供应商](#⑤-配置-api-供应商) | 3 min |
| ⑥ | [初始化运行](#⑥-初始化运行) | 2 min |

---

### ① 下载 QClaw

QClaw 是腾讯推出的 AI 智能助手桌面应用，帮你一键完成环境配置。

<p align="center">
  <a href="https://qclaw.qq.com/">
    <img src="https://img.shields.io/badge/🐧_下载_QClaw-立即下载-FF4D4F?style=for-the-badge&logo=qq" alt="下载 QClaw">
  </a>
</p>

下载安装后，打开 QClaw，对它说：

> **"帮我在 D 盘下载 Claude Code"**

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide1.png" alt="对QClaw说帮我下载Claude Code" width="600">
</p>

QClaw 会自动帮你完成下载和安装。完成后会告诉你 Claude Code 已就绪。此时打开电脑power shell输入Qclaw给定的类似（& "D:\Claude Code\claude.cmd"）命令。会出现以下界面的情况，接下来需要我们继续配置。

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide2.png" alt="QClaw下载完成" width="600">
</p>

---

### ② 安装 Claude Code

如果你已经通过 QClaw 完成了安装，**跳过此步**。

<details>
<summary><b>手动安装（可选）</b></summary>

**Windows PowerShell：**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**macOS / Linux：**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**验证安装：**
```bash
claude --version
# 输出：2.1.159 (Claude Code)
```
</details>

---

### ③ 下载 CCSwitch

CCSwitch 是一个开源的路由工具，让 Claude Code 可以接入 DeepSeek 等第三方 API 供应商。

<p align="center">
  <a href="https://www.ccswitch.io/zh/">
    <img src="https://img.shields.io/badge/🌐_官网下载-CCSwitch.io-2979FF?style=for-the-badge" alt="官网下载">
  </a>
  &nbsp;
  <a href="https://pan.baidu.com/s/1edWG3IxFLOavdNSf5vVjFw?pwd=2222">
    <img src="https://img.shields.io/badge/📦_百度网盘-提取码_2222-2979FF?style=for-the-badge&logo=baidu" alt="百度网盘">
  </a>
</p>

---

### ④ 获取 DeepSeek API Key

> 💡 DeepSeek 新用户注册即送 **500 万 tokens**，足够日常开发使用！

1. 访问 [DeepSeek 开放平台](https://platform.deepseek.com/)
2. 注册/登录账号

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide3.png" alt="创建DeepSeek APIkeys" width="600">
</p>

3. 进入 **API Keys** 页面
4. 点击 **创建 API Key**
5. ⚠️ **立即复制保存！** API Key 只显示一次，关闭后无法再次查看


---

### ⑤ 配置 API 供应商

1. 打开 **CCSwitch**，点击右上角 **+** 号

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide4.png" alt="添加供应商" width="600">
</p>

2. 选择 **DeepSeek** 作为供应商类型
3. 粘贴你在上一步创建的 **API Key**
4. 点击 **添加**
5. 回到主界面，**启用** 刚创建的 DeepSeek 供应商
6. 点击claude code桌面图标，打开路由器。

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide5.png" alt="添加供应商" width="600">
</p>

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide6.png" alt="添加供应商" width="600">
</p>

配置完成后的供应商详情：

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide7.png" alt="供应商配置详情" width="600">
</p>

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide8.png" alt="供应商配置详情" width="600">
</p>

### ⑥ 配置环境变量

为了让 Claude Code 更丝滑地使用 DeepSeek：

1. 访问 [DeepSeek API 文档 - Agent 工具接入](https://api-docs.deepseek.com/zh-cn/)
2. 找到对应你操作系统的环境变量配置命令
3. 把你的 API Key 替换进去，粘贴到终端/powershell执行

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide9.png" alt="环境变量配置" width="600">
</p>

```powershell
# Windows PowerShell 示例
$env:DEEPSEEK_API_KEY="sk-your-api-key-here"
```

打开 PowerShell / 终端，运行以下命令：

```powershell
# Windows PowerShell
& "D:\Claude Code\claude.cmd"

# 或者如果你使用默认安装路径
claude
```

一路**按 Enter** 走完初始化配置：

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide10.png" alt="初始化配置" width="600">
</p>

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide11.png" alt="初始化配置" width="600">
</p>


最后进入终端界面：

<p align="center">
  <img src="docs/images/Claude-Code-Free-Guide12.png" alt="Claude Code 欢迎界面" width="600">
</p>

之后你就可以在终端里对 Claude Code 发号施令了：

```bash
# 试试这些
claude "帮我分析这个项目的代码结构"
claude "给 auth 模块写单元测试"
claude "修复 linter 报告的所有错误"
```

---

## 💰 成本对比

| 方案 | 月费 | 适合场景 |
|------|:---:|------|
| **本方案（DeepSeek API）** | ¥0 ~ ¥20 | 日常开发，个人项目 |
| Claude Pro | ¥140 ($20) | 需要原生 Claude 体验 |
| Claude Max | ¥1400 ($200) | 重度使用 |
| GitHub Copilot | ¥70 ($10) | IDE 内补全为主 |

> 🎉 DeepSeek API 定价极低，500 万免费 tokens ≈ 处理几百万行代码！

---

## 🏗️ 架构一览

```
你 ──→ Claude Code ──→ CCSwitch (路由) ──→ DeepSeek API
  │                      │
  │  终端交互            │  透明转发
  │  代码理解             │  多供应商切换
  │  文件编辑             │  成本控制
  └──────────────────────┘
```

Claude Code 不知道背后是 DeepSeek 还是 Anthropic 在响应——你只需要在 CCSwitch 里启停供应商即可无缝切换。

---

## ❓ 常见问题

<details>
<summary><b>🔐 Claude Code 需要 Anthropic 账号吗？</b></summary>

首次运行需要登录 Anthropic 账号（免费注册），之后通过 CCSwitch 路由到 DeepSeek，**不消耗 Anthropic 额度**。
</details>

<details>
<summary><b>💸 真的完全免费吗？</b></summary>

DeepSeek 赠送的 500 万 tokens 用完前完全免费。之后按量付费，价格仅为 Claude 官方 API 的 **1/50 ~ 1/100**。日常开发一个月几块钱足矣。
</details>

<details>
<summary><b>⚡ DeepSeek 的速度和效果如何？</b></summary>

DeepSeek V3/R1 在编程任务上表现优异，Codeforces 评分与 Claude 3.5 Sonnet 相当。日常编码体验几乎没有差异。
</details>

<details>
<summary><b>🔄 可以同时使用多个供应商吗？</b></summary>

可以！CCSwitch 支持同时配置 DeepSeek、OpenAI、通义千问等多个供应商，随时切换或组合使用。
</details>

<details>
<summary><b>🖥️ macOS 能用吗？</b></summary>

完全支持。Claude Code 和 CCSwitch 都有 macOS 版本，流程基本相同。
</details>

<details>
<summary><b>⚠️ 这样做合规吗？</b></summary>

CCSwitch 是一个合规的第三方工具，通过标准 API 协议转发请求。你使用的是自己合法获取的 DeepSeek API Key，不存在侵权或违规问题。
</details>

---

## 🎯 效果演示

```bash
$ claude "帮我分析这个 Python 项目的架构"

我来分析你的项目结构...

📁 项目结构：
├── src/
│   ├── auth/        # 认证模块（JWT + OAuth2）
│   ├── api/         # REST API 路由层
│   ├── models/      # SQLAlchemy 数据模型
│   └── utils/       # 工具函数
├── tests/           # 单元测试
└── config/          # 配置文件

✅ 发现 3 个可优化点：
  1. auth/jwt.py:45 - token 过期时间硬编码
  2. api/users.py:112 - N+1 查询问题
  3. utils/cache.py:28 - 无缓存失效策略

需要我帮你修复吗？
```

---

## 🤝 贡献

欢迎提 Issue 和 PR！

- 🐛 发现 BUG → [提交 Issue](../../issues)
- 💡 有更好的方案 → [提交 PR](../../pulls)
- ⭐ 觉得有用 → **点个 Star 支持一下！**

---

## 📜 相关链接

- [Claude Code 官方文档](https://code.claude.com/docs/en/overview)
- [DeepSeek 开放平台](https://platform.deepseek.com/)
- [CCSwitch 官网](https://www.ccswitch.io/zh/)
- [QClaw 下载](https://qclaw.qq.com/)

---

<p align="center">
  <b>如果这个教程帮到了你，请给一个 ⭐ Star！</b><br>
  <sub>让更多人知道可以用免费 API 驱动 Claude Code 🚀</sub>
</p>

---

<sub>📝 最后更新：2026-06-02 &bull; 📖 遵循 MIT License &bull; 🔗 欢迎 Fork 和分享</sub>
