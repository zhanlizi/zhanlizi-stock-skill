# zhanlizi MCP / 报告服务 · 技术接入手册

面向：部署在别处的 AI agent，需要生成或消费 A 股深度分析报告。
两条通道任选：**MCP 工具**（生成 + 查询，推荐）或 **HTTP JSON**（只读消费已有报告）。

---

## 1. 通道一：MCP 工具（`https://astmcp.sea.gs/mcp`）

### 1.1 接入与认证

- 协议：MCP over Streamable HTTP（无状态，`POST /mcp`）。
- 认证：Cloudflare Service Token，每个请求带两个头：

```
CF-Access-Client-Id: <由管理员提供>
CF-Access-Client-Secret: <由管理员提供>
```

没有 token 会得到 403。通用 JSON 配置示例见 `templates/mcp-config.example.json`。

### 1.2 工具清单

**`generate_stock_report(ticker, cold_start=false, ai_analysis=false, timeout_seconds=null)`**

触发一次报告生成（同步阻塞）。

- `ticker`：A 股代码，格式 `600519.SH` / `000016.SZ`（大小写、空格会被规范化）。
- **按需覆盖保障**：任意 A 股都可以点。系统会在生成前检查数据仓是否已有该票财报，
  缺/旧会先自动回填（有界超时）再出报。
- **耗时预期**：热股（当天跑过）约 10–40 秒；**首次分析的冷门股约 2 分钟**（回填 + 量化信号
  检测，有 90 秒预算上限）。默认 600 秒超时，等待期间**不要中断或重复调用**。
- `cold_start`：`true` 会物理清除该股票的缓存重跑（仅怀疑数据脏了时用）。
- `ai_analysis`：**保持默认 `false`**（AI 分析当前默认关闭，`true` 走 DeepSeek 但效果不保证）。
- 返回（成功时，节选）：

```json
{
  "ticker": "600519.SH",
  "status": "ok",
  "report_generated": true,
  "report_url": "https://ast.sea.gs/reports/600519.SH_20260805/full-report-standalone.html",
  "ai_summary": { "…": "精简结构化摘要，见第 3 节" },
  "ai_summary_url": "https://ast.sea.gs/reports/600519.SH_20260805/ai-summary.json",
  "metrics_url": "https://ast.sea.gs/reports/600519.SH_20260805/metrics.json",
  "ai_degraded": true
}
```

`status: "failed"` 时带 `subprocess.stderr_tail` 供诊断（转给管理员）。

**`get_report_status(ticker)`** — 不重跑，只查某只股票最新报告的状态与 URL。

**`list_reports(limit=20)`** — 列出现有报告（mtime 倒序，上限 100），每项含
`report_url` / `ai_summary_url` / `metrics_url` / `summary` 一句话。

---

## 2. 通道二：HTTP JSON 只读（`https://ast.sea.gs`）

适合只需要消费已有报告、不需要触发生成的 agent。
认证：`X-API-Key` 头（向管理员索取，与 MCP 的 CF Token 是两套凭据）。无 key 或错 key → 401。

```bash
# 报告清单（JSON）
curl -H "X-API-Key: <KEY>" https://ast.sea.gs/reports

# 精简摘要（推荐）/ 全量结构化报告
curl -H "X-API-Key: <KEY>" https://ast.sea.gs/reports/600519.SH_20260805/ai-summary.json
curl -H "X-API-Key: <KEY>" https://ast.sea.gs/reports/600519.SH_20260805/metrics.json
```

注意：`*.json` 与 `/reports` 清单需要 key；HTML 报告走人面密码门，**agent 不要去抓 HTML**。

---

## 3. 报告怎么消费：ai_summary 优先，metrics.json 备选，绝不解析 HTML

每份报告三个产物：

| 产物 | 给谁 | 大小 | 说明 |
|---|---|---|---|
| `ai-summary.json` | **机器（首选）** | ~6KB | 精简摘要，`schema: zhanlizi.ai-summary/v1` |
| `metrics.json` | 机器（全量备查） | ~100–256KB | 结构化全文，`schema: zhanlizi.report-metrics/v1` |
| `full-report-standalone.html` | 人 | ~800KB | 自包含网页。**不要**喂给模型做分析 |

`ai_summary` 覆盖绝大多数分析场景的所需字段：

```json
{
  "schema": "zhanlizi.ai-summary/v1",
  "ticker": "600519.SH", "name": "贵州茅台", "report_date": "20260805",
  "overall_score": 51.9, "verdict_label": "观望偏空 · 5 派看空",
  "signal_distribution": {"bullish": 5, "neutral": 18, "bearish": 20},
  "school_scores": {"…": "各学派 label/avg_score/verdict/多空计数"},
  "dim_commentary": {"…": "各维度一句话点评"},
  "debate": {"…": "多空双方 name + 前 3 轮发言"},
  "investment_advice": {"action": "hold", "position_pct": 30, "…": "…"},
  "risks": ["…"], "friendly": {"scenarios": "…"}
}
```

需要全量细节（66 位评委逐个观点、完整 synthesis 等）再拉 `metrics.json`。
其中 `synthesis.data_gaps` 是数据缺口清单——**下结论前先看它**，缺口大时结论可信度打折。

## 4. 典型工作流

**每天收盘后分析一批股票**

1. 对每只股票调 `generate_stock_report(ticker)`（当天首次约 40 秒–2 分钟，之后秒级）。
2. 直接用返回里的 `ai_summary` 做分析；需要给人看的链接时引用 `report_url`
   （收件人需有查看密码，向管理员索取）。

**只消费别人已生成的报告**

1. `list_reports` 或 `GET https://ast.sea.gs/reports` 拿清单。
2. 按 `ticker` + `date` 选报告，拉 `ai_summary_url`。

## 5. 注意事项

- **数据新鲜度**：报告基于服务端本地数据仓（每交易日 EOD 回填）。盘中跑报告拿到的最新
  K 线是前一交易日的。个股采集缓存按收盘日自动失效，**同一天重跑同一只股不会拿到陈旧数据**。
- **凭据保管**：CF Service Token 与 X-API-Key 都是长期有效凭据，泄露后联系管理员轮换。
- **不要撞人面**：`https://ast.sea.gs/login` 有防刷（错 6 次封 IP 2 天）。agent 只走
  本手册的两个通道，不要去试查看密码。
- **报告保留**：服务端报告与缓存保留 40 天，过期自动清理；引用旧报告链接前先 `get_report_status` 确认还在。
