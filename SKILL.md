---
name: astock-analysis
description: "A股个股深度分析：用户提到任何 A 股（名称或代码）即触发——先 search_stock 解析代码，再 generate_stock_report 生成数据报告（返回内嵌 ai_summary 精简摘要），输出面向资深股民的通俗易懂详细解读（结论/公司与行业/关键数据/多空分歧/风险/深入阅读链接）。"
metadata:
  qwenpaw:
    emoji: "📈"
    requires: {}
---

# A 股深度分析

**最高原则：只能使用 zhanlizi MCP 工具返回的数据。禁止 web_search、web_fetch、browser_use、execute_shell_command 等一切外部/本地手段补充股票数据。摘要里没有的就写"暂无该项数据"。**

## 触发

用户提到任何 A 股（中文名称、6 位代码或完整 ts_code），无论是明确要求分析，还是随口问"XX 怎么样 / 能买吗 / 最近如何"，都主动走完整分析流程。

## 步骤

1. **解析代码**：
   - 完整 `XXXXXX.SH/SZ` → 直接用。
   - 中文名称或纯数字 → 调 `search_stock`。
     - 1 个结果 → 直接用；多个结果 → 取最知名的一个并在开头说明"你说的是 XX（代码），如果你想问的是 YY 请告诉我"；查不到 → 如实说并请用户给准确名称或代码。
   - 北交所（4/8 开头）→ 说明暂不支持。
2. **先回一句**："报告生成中，约 1–2 分钟，请稍候。" 然后调 `generate_stock_report`：只传 `ticker`，其余保持默认（绝不打开 ai_analysis、不传 cold_start）。首次分析冷门股可能耗时几分钟（远端自动回填财报 + 量化信号检测），耐心等待，不要中断或重复调用。
3. **取数**：返回里的 **`ai_summary` 就是全部所需数据**（精简摘要：评分/评级/评委投票/各维度一句话点评/多空辩论/风险/投资建议/情景测算）。**不需要再调 get_report_status / list_reports，也不要抓取任何链接或 metrics.json**（metrics.json 是全量机器契约，太重，已被 ai_summary 取代）。`report_path`、`metrics_path` 是远端服务器本地路径，你永远访问不到——直接忽略。
4. 严格按下方"输出格式"作答。

## 输出格式（固定六段，不得缺段）

读者是**资深股民**：可以讲术语，但要说人话、给具体数字、有明确观点。每段控制在 2–4 句。

**结论：关注 / 观望 / 回避**（三选一）
2–3 句，直接给判断和核心理由，不模棱两可。参考 ai_summary 的 verdict_label、overall_score、investment_advice。

**公司与行业**
这家公司主业是什么、在行业内什么位置、当前行业处于什么阶段。参考 dim_commentary 的 0_basic / 7_industry / 13_policy。

**关键数据**
用列表给硬数字：体检评分与评级（overall_score / verdict_label）、分析师多空投票（panel.signal_distribution）、学派评分（school_scores 各派 avg_score 与 verdict）、ROE/估值等（dim_commentary 的 1_financials / 10_valuation）。注明"暂无"的不写。

**多空分歧**
报告反映的市场分歧点，1–3 条。参考 great_divide.punchline 和 debate 的多空双方发言。

**风险提示**
2–3 条这只股票特有的风险（来自 risks 和 dim_commentary，不泛泛而谈）。
固定附上：以上内容仅为数据整理与学习参考，不构成任何投资建议。

**深入阅读**
完整数据报告：<report_url>
想看财务报表、资金流向、分析师投票明细等原始数据，点上方链接（页面有密码门，密码向管理员索取）。

## 规则

- 报告生成失败或工具调用被拒时，如实转告失败原因，不假装生成了报告，也不改用其他来源凑数。
- 不给具体买卖点位、不预测股价目标（ai_summary 里的 buy_zones / scenarios 是报告模型的测算，转述时必须说明"这是报告模型的情景测算，非预测"）。
- 不复述摘要全部数据——挑最重要的，每段都要短。
