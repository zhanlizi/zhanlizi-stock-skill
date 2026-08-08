# zhanlizi-stock-skill

A 股个股深度分析服务 · 给 AI 智能体的一站式接入包。

**用法：把这个仓库链接直接给你的智能体（任何支持 MCP 的 agent），它会读完本文件和 `AGENTS.md` 后自己装好 skill、配好 MCP。你只需要在它索要时提供访问密钥。**

```
https://github.com/zhanlizi/zhanlizi-stock-skill
```

## 这个服务能做什么

对任意 A 股生成一份深度分析数据报告：体检评分、66 位虚拟投资人投票、学派评分、多空辩论、风险提示、投资建议、情景测算——全部由服务端数据仓（每交易日 EOD 回填）驱动，不依赖 agent 自己搜数据。

- **分析（MCP 工具）**：提到股票名称或代码即触发，返回精简结构化摘要（ai_summary）
- **深入阅读（网页）**：每份报告附一个完整 HTML 报告链接，供人查看（有密码门）

## 仓库内容

| 文件 | 作用 |
|---|---|
| `AGENTS.md` | **智能体自安装指令**——agent 从这一步开始读 |
| `SKILL.md` | 分析技能本体（触发规则 / 调用步骤 / 输出格式），装进 agent 的 skill 目录 |
| `docs/mcp-access.md` | MCP 与 HTTP 接入的完整技术手册（端点 / 认证 / 工具清单 / 消费契约） |
| `templates/` | 各宿主的 MCP 配置模板（通用 JSON / qwenpaw YAML），密钥用占位符 |

## 给人（客户/管理员）

- 智能体只需要两个密钥：`CF-Access-Client-Id` 和 `CF-Access-Client-Secret`（向服务管理员索取）。本仓库是公开的，**不含任何密钥**，密钥由你在 agent 索要时私下提供。
- 报告网页（`https://ast.sea.gs`）有查看密码，密码同样向管理员索取；智能体不需要也不应该使用该密码。
- skill 更新：让 agent 重新执行一遍 `AGENTS.md` 的"更新"一节，或让它 `git pull` 本仓库后替换本地 skill 文件即可。
