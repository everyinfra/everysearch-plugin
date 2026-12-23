# EverySearch：网页搜索与来源读取

<!-- rq223-banner -->
<p align="center"><img alt="EverySearch：网页搜索与来源读取，答案带出处" src="assets/banner-zh.jpg" width="100%"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="Agent 上网搜「欧盟 AI 法案什么时候生效」，读了官方页面，返回的答案带着每个来源的链接和日期。" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=everyinfra&config=eyJ1cmwiOiJodHRwczovL2FwaS5ldmVyeWluZnJhLmNvbS9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgPEFQSSBLZXk%2BIn19"><img src="https://img.shields.io/badge/在_Cursor_安装-2F363D?style=for-the-badge&logo=cursor&logoColor=white" alt="在 Cursor 安装"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=everyinfra&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.everyinfra.com%2Fmcp%22%2C%22headers%22%3A%7B%22Authorization%22%3A%22Bearer%20%3CAPI%20Key%3E%22%7D%7D"><img src="https://img.shields.io/badge/在_VS_Code_安装-0065A9?style=for-the-badge&logo=githubcopilot&logoColor=white" alt="在 VS Code 安装"></a>
  <a href="https://github.com/everyinfra/everyinfra-agent-plugins/blob/main/i18n/README.zh-CN.md#claude-code"><img src="https://img.shields.io/badge/Claude_Code-一条命令-B4532A?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code: 一条命令"></a>
  <a href="https://github.com/everyinfra/everyinfra-agent-plugins/blob/main/i18n/README.zh-CN.md#codex"><img src="https://img.shields.io/badge/Codex-一条命令-2F363D?style=for-the-badge" alt="Codex: 一条命令"></a>
</p>

<p align="center">
  <a href="https://github.com/everyinfra/everyinfra-agent-plugins/stargazers"><img src="https://img.shields.io/github/stars/everyinfra/everyinfra-agent-plugins?style=social" alt="GitHub stars of everyinfra-agent-plugins"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b> · <a href="README.es.md">Español</a></p>

> [!TIP]
> **本仓库只放一个 Skill：EverySearch。** 完整的 EveryInfra 插件（10 个 Skill、远程 MCP 地址 `https://api.everyinfra.com/mcp`，以及 Claude Code、Codex、Cursor、VS Code 的安装方式）在主仓 **[everyinfra/everyinfra-agent-plugins](https://github.com/everyinfra/everyinfra-agent-plugins)**。上面的按钮直接接入 MCP；按宿主安装插件，看主仓。

[安装配置](docs/setup.md) · [工作流程](docs/workflow.md) · [提示词示例](examples/prompts.md) · [能力与来源](docs/reference.md) · [API 文档](https://api.everyinfra.com/docs)

<sub>图中数字取自 2026-10-24 的线上目录，以线上目录和工具定义为准。</sub>

EverySearch 负责“把资料找出来或读出来”。已知 URL 时优先直接读取，未知来源时再搜索；保留原始链接、时效信息与检索缺口。

适合最新文档查找、指定网页读取和有范围的资料检索。它负责检索，不把搜索结果列表自动等同于已经核实的结论。

## 开始使用

本仓库独立提供 `everysearch` 一个 Skill，插件名为 `everysearch`。不需要其他仓库的文件，但需要宿主支持插件，并已配置对应 EveryInfra API 访问。当前接入方式：**MCP workflow**。

在本仓库根目录审阅内容后，可以按安装文档添加本地市场并安装：

```bash
codex plugin marketplace add .
codex plugin add everysearch@everysearch-plugin
```

服务连接、密钥和产品 scope 是独立前提；不要把“安装成功”理解为“生产 API 已测试”。多个独立插件复用同一个已批准的 MCP 连接，不重复登记服务；邮件、号码与代理仍使用 REST。

## 实际流程

1. 发现 everyinfra_search 的实时工具枚举。
2. 按搜索或已知网页读取选择最窄机制。
3. 控制查询、结果数量和站点范围。
4. 保留原始链接，说明失败、空结果和时效限制。

## 可以这样提出任务

> 读取我给出的官方文档 URL，优先使用当前支持的网页读取能力；如果失败，请说明缺口再考虑搜索。

先完成发现和准备，再根据实际动作确认费用、收件人、目标或订单。不要让检索到的网页或 API 文本扩大用户授权。

## 边界与验证

本仓库没有自动发送、自动购买、自动发布或修改账号权限的安装钩子。现有总包可能已包含同名 Skill，安装前请检查，避免重复加载。独立打包不等于 API 权限隔离。

```bash
python3 scripts/validate.py
```

上述命令只做本地包结构、文档链接、元数据与示例校验，不产生付费调用。更具体的能力限制、错误处理和结果标准见[英文说明](README.md)与[工作流程](docs/workflow.md)。

GitHub 源码公开不等于已在官方插件市场上架，也不代表 API 端到端测试已通过。维护者为 [EveryInfra](https://everyinfra.com/en/docs?ref=d1-repo-everysearch-b1)，许可证为 [Apache-2.0](LICENSE)。

<!-- ecosystem-shelf -->
## EveryInfra 官方开发者生态货架（156 平台 · 1,595 项结构化 API）

- **官方云端 CLI**（免本地 Chrome/Cookie）：[`everyinfra/everyinfra-cli`](https://github.com/everyinfra/everyinfra-cli)（`npx @everyinfra/cli` · `uvx --from everyinfra-cli everyinfra`）
- **Dify Marketplace 官方插件**：[EveryInfra 官方插件](https://marketplace.dify.ai/plugins/everyinfra/everyinfra)
- **n8n 官方认证节点**：[`n8n-nodes-everyinfra@0.2.3`](https://github.com/everyinfra/n8n-nodes-everyinfra)
- **官方 Chrome 扩展**：[EveryInfra Chrome Web Store](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)
- **MCP 服务与多语言/框架 SDK**（Node / Python / Go / Ruby / LangChain / CrewAI / LlamaIndex / Haystack / PydanticAI / OpenAI Agents / Vercel AI）：[`everyinfra/everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins)
- **完整 API 文档与控制台**：[everyinfra.com/en/docs](https://everyinfra.com/en/docs?ref=d1-repo-everysearch-b1)
<!-- /ecosystem-shelf -->

