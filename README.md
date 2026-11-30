# 标准查询管家 Skill / Bzcha Standard Query Skill

[中文](#中文) | [English](#english)

## 中文

这是一个可复用的 Agent Skill，指导 AI 助手通过 [标准查询管家](https://www.bzcha.com/) 的公开网页查询标准。它适合查询标准号、名称、状态、发布日期、实施日期、分类、相关公告及公开标准清单。

**适用场景：**“GB/T 1.1-2020 现在是否现行？”“查找网络安全领域的国家标准。”“这条公告涉及哪些标准？”

### 安装与使用

技能文件位于 [`bzcha-standard-query/SKILL.md`](bzcha-standard-query/SKILL.md)。将 `bzcha-standard-query` 目录安装到支持 Agent Skills 的工具中，并为代理提供网页浏览或搜索能力。

- **OpenClaw**：复制到工作区 `skills/` 或 `~/.openclaw/skills/`。
- **Codex**：复制到工作区 `.agents/skills/` 或个人技能目录，随后开启新会话。
- **ChatGPT**：若账号或工作区支持上传 Skills，可上传包含 `bzcha-standard-query` 目录的 ZIP；功能是否可用取决于产品设置。
- **DeepSeek 与其他模型 API**：模型接口不会自动加载本地 `SKILL.md`。请在代理应用中读取该文件，把流程说明提供给模型，并接入网页读取或搜索工具。

**示例提问：**“用标准查询管家查询 GB/T 1.1-2020 是否现行，列出发布日期、实施日期和详情页链接。”

此技能是公开网页查询流程，**不是** bzcha.com 的开放 API 或 MCP 服务。没有网页访问能力的模型无法执行实时查询。标准效力与正式文本应以发布机构原文为准。

## English

This reusable Agent Skill guides AI assistants to look up standards through the public pages of [Bzcha](https://www.bzcha.com/), a Chinese standards information website. It covers standard numbers and titles, current status, publication and implementation dates, classifications, related notices, and public standard lists.

**Example tasks:** “Is GB/T 1.1-2020 currently effective?” “Find Chinese national standards about cybersecurity.” “Which standards are listed in this notice?”

### Install and use

The skill instructions are in [`bzcha-standard-query/SKILL.md`](bzcha-standard-query/SKILL.md). Install the `bzcha-standard-query` directory in an Agent Skills compatible tool, and give the agent a web browsing or search tool.

- **OpenClaw:** Copy the directory to your workspace `skills/` or `~/.openclaw/skills/`.
- **Codex:** Copy it to your workspace `.agents/skills/` or personal skills directory, then start a new session.
- **ChatGPT:** If your account or workspace supports Skill uploads, upload a ZIP containing the `bzcha-standard-query` directory. Availability depends on product settings.
- **DeepSeek and other model APIs:** A model API does not load a local `SKILL.md` by itself. Your agent application must read the file, provide its workflow to the model, and connect a web browsing or search tool.

**Example prompt:** “Use Bzcha to check whether GB/T 1.1-2020 is currently effective. Include its publication date, implementation date, and detail-page link.”

This skill is a **public web lookup workflow**, not a Bzcha API or MCP server. Real-time lookup requires web access. For authoritative status and full text, consult the issuing body's original publication.
