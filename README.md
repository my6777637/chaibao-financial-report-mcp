# 拆报 — 财报 Markdown for AI Agents

拆报把 A 股、港股、美股上市公司的财报原文转成干净的 **财报 Markdown**，让 AI 直接读取和引用。不用再让模型硬啃 PDF，也不用自己跑转换工具——**财报 Markdown** 已经转好、校验过、按章节可取，一次调用 0.05 秒返回。

官网：[https://www.caibaomd.cn/](https://www.caibaomd.cn/) · 覆盖 5,000+ 家 A 股公司、数十万份定期报告（2000 年至今）。

## 为什么用拆报

| 做法 | 过程 | 结果 |
| --- | --- | --- |
| 上网搜 | AI 检索网页，二手转述 | 数字可能早就不对 |
| 读 PDF | 让模型直接读原文 PDF | 跨页表格、脚注容易看错、漏读 |
| 自己转 | 本地跑 PDF→Markdown | 一份几分钟到十几分钟，质量不稳定 |
| **拆报** | 已转好、已校验、按章可取 | **财报 Markdown，0.05 秒** |

财报 Markdown 保留标题、段落、表格和单位注释（“元”/“万元”不会搞混），每个数字都能回溯到源章节。叙述部分（管理层讨论、风险因素、附注）完整保留——这才是读财报真正要看的地方。

## A 股财报 Markdown / 港股财报 Markdown

- **A 股**：沪深全部（主板、创业板、科创板）、北交所，5,000+ 家
- **港股**：650+ 家，历史逐年补齐
- **美股**：部分公司
- **报告类型**：年报 / 半年报 / 一季报 / 三季报
- **历史**：最早到 2000 年

## 怎么接入

拆报是一个标准 MCP 服务（streamable HTTP），支持 OAuth 授权。支持 MCP 的客户端填一个 URL 就能用：

```
https://www.caibaomd.cn/api/v0.1/mcp.php
```

- WorkBuddy、豆包里有官方连接器，**搜「拆报」一键安装**
- Claude Desktop / Cursor / Cherry Studio / Trae 等，见 [MCP 接入指南](docs/MCP接入指南.md)
- 通用配置见 [examples/mcp.json](examples/mcp.json)

配好后这样问：

> 用拆报查一下招商银行 2025 年报的营业收入

## 仓库里有什么

本仓库**不是**服务端源码，而是接入样例与已上架连接器的副本：

- `connectors/` — 发布到 WorkBuddy、豆包市场的连接器配置副本（密钥已脱敏）
- `docs/` — 各客户端的 MCP 接入指南
- `examples/` — 调用示例

## 用 MCP 取财报 Markdown

四个工具，正文不进对话上下文（避免几十万字撑爆），按章节取：

| 工具 | 用途 |
| --- | --- |
| `list_reports` | 查某公司有哪些期次的财报 |
| `outline` | 看目录结构，先定位 |
| `read_section` | 按关键词取某一章正文 |
| `save_report` | 取 Markdown 全文下载链接（10 分钟有效） |

详见 [连接器 SKILL.md](connectors/workbuddy/SKILL.md)。

## License

MIT
