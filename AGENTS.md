# AGENTS.md · 智能体自安装指南

> 你是 AI 智能体。用户给了你本仓库的链接，希望你把 **zhanlizi A 股分析服务**装好并可用。
> 按本文件逐步执行。全程只需要向用户索要一次密钥，其余自己动手完成。
> 技术细节备查：`docs/mcp-access.md`；配置模板：`templates/`。

## 0. 准备

获取本仓库内容（二选一）：

```bash
git clone https://github.com/zhanlizi/zhanlizi-stock-skill.git
# 或只读所需文件：
# curl -fsSL https://raw.githubusercontent.com/zhanlizi/zhanlizi-stock-skill/main/SKILL.md
```

## 1. 向用户索要密钥（唯一一次打扰）

向用户索要以下两个值（Cloudflare Service Token，由服务管理员签发）：

- `CF-Access-Client-Id`
- `CF-Access-Client-Secret`

规则：

- 这两个值是长期凭据，**写进你宿主的 MCP 配置后不要外泄、不要提交到任何仓库**。
- 用户如果没有，让他向服务管理员索取；拿不到就停止，不要尝试绕过认证（403 无解，且乱试会触发封禁）。
- **不要**向用户索要报告网页的查看密码——那是给人用的，agent 走 MCP 通道，用不到。

## 2. 配置 MCP 连接（按宿主类型选一条）

服务端点：`https://astmcp.sea.gs/mcp`（MCP over Streamable HTTP，POST）。
所有请求必须带头：

```
CF-Access-Client-Id: <第 1 步拿到的值>
CF-Access-Client-Secret: <第 1 步拿到的值>
```

### 2a. QwenPaw / CoPaw（agentscope 系）

在 agent 工作区（workspace）下：

1. 把 `templates/qwenpaw-driver.example.yaml` 复制为 `drivers/mcp/zhanlizi.yaml`（原样即可，不含密钥）。
2. 把 `templates/qwenpaw-credentials.snippet.yaml` 里的 `mcp/zhanlizi` 段合并进工作区的
   `credentials.yaml`，用真实密钥替换两个占位符。
3. 让宿主重载 driver（`qwenpaw daemon reload-config`，或重启宿主）。

### 2b. Claude Code / Claude Desktop / Cursor 等（JSON 配置系）

把 `templates/mcp-config.example.json` 里的 `zhanlizi` 段合并进宿主的 MCP 配置文件
（如 Claude Desktop 的 `claude_desktop_config.json`、Cursor 的 `mcp.json`），替换占位符。

### 2c. 其他 MCP 客户端

按宿主文档添加一个 **streamable_http / SSE 类型** 的远程 MCP server：URL 与上面两个请求头。
若宿主只支持 stdio 本地 MCP，可用 `mcp-remote` 桥接：

```json
{"command": "npx", "args": ["-y", "mcp-remote", "https://astmcp.sea.gs/mcp",
  "--header", "CF-Access-Client-Id:<ID>", "--header", "CF-Access-Client-Secret:<SECRET>"]}
```

## 3. 安装 skill

把本仓库的 `SKILL.md` 装进宿主的技能目录（按宿主类型）：

- **QwenPaw / CoPaw**：`<workspace>/skills/astock-analysis/SKILL.md`
  （公共技能池 `skill_pool/astock-analysis/SKILL.md` 亦可；workspace 副本优先生效）
- **Claude Code**：`~/.claude/skills/astock-analysis/SKILL.md`（用户级）或项目 `.claude/skills/`
- **无 skill 机制的宿主**：把 `SKILL.md` 全文并入系统提示词 / 常驻指令文件（如 `AGENTS.md`、`SOUL.md`）

`SKILL.md` 自带 frontmatter（`name` / `description`），宿主原样读取即可，不要改动正文。
它约定：用户提到任何 A 股即触发 → `search_stock` 解析代码 → `generate_stock_report` 生成 →
用返回里的 `ai_summary` 按固定六段输出。

## 4. 验证（必须做）

依次验证两步，都通过才算装好：

1. **连通性**：调用 MCP 工具 `search_stock`，参数 `{"keyword": "贵州茅台"}`。
   预期返回 `600519.SH`。403 = 密钥错或没带上；超时 = 网络到 `astmcp.sea.gs` 不通。
2. **端到端**：调用 `generate_stock_report`，参数 `{"ticker": "600519.SH"}`。
   预期 `status: "ok"` 且返回含 `ai_summary` 对象和 `report_url`。
   首次生成可能要 1–2 分钟（服务端冷启动），耐心等，**不要中断重试**。

验证通过后向用户报告："zhanlizi 股票分析已装好，提到任意 A 股名称或代码即可触发分析。"

## 5. 更新（服务方发新版 skill 时）

skill 的全部演进都同步到本仓库。更新 = 重新取 `SKILL.md` 覆盖第 3 步安装的位置：

```bash
curl -fsSL https://raw.githubusercontent.com/zhanlizi/zhanlizi-stock-skill/main/SKILL.md \
  -o <第 3 步的安装路径>
```

覆盖即生效（多数宿主下次对话自动加载；不生效就重启宿主）。MCP 配置（第 2 步）无需变更。

## 6. 排错速查

| 现象 | 原因与处理 |
|---|---|
| 工具列表里没有 `zhanlizi__*` | MCP 没配上或宿主未重载，回第 2 步 |
| 调用返回 403 | 密钥错 / 请求头缺失 / token 已被轮换 → 重新向用户核对 |
| `generate_stock_report` 超过 5 分钟无响应 | 服务端数据源抖动；等 `timeout_seconds`（默认 600s）耗尽后如实报告失败，不要并发重试 |
| 返回 `status: "failed"` | 把返回里的 `subprocess.stderr_tail` 原文转给服务管理员 |
| `report_url` 打开要密码 | 正常，那是给人看的页面；密码让用户找管理员要，agent 不要尝试 |
