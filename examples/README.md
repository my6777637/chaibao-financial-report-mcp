# 调用示例

拆报是 MCP 服务，所有能力通过 MCP 工具调用（不是 REST API）。配好客户端后，用自然语言提问即可。

## 配置

[mcp.json](mcp.json) 是通用配置，适用于任何支持 streamable HTTP 的客户端：

```json
{
  "mcpServers": {
    "chaibao": {
      "type": "streamableHttp",
      "url": "https://www.caibaomd.cn/api/v0.1/mcp.php"
    }
  }
}
```

首次连接会打开浏览器走 OAuth 授权，登录后无需再操作。

## 提问示例

**查清单**

> 用拆报查一下宁德时代有哪些年报

**看目录**

> 用拆报看看贵州茅台 2025 年报的目录结构

**读某章正文**

> 用拆报读一下招商银行 2025 年报里"管理层讨论"这一章

**取全文下载链接**

> 用拆报给我一份比亚迪 2025 年报的 Markdown 全文

**跨公司对比**

> 用拆报下载招商银行和兴业银行的 2025 年报，对比两家的不良率和拨备覆盖率

## 四个工具

| 工具 | 用途 |
| --- | --- |
| `list_reports` | 查某公司有哪些期次的财报 |
| `outline` | 看目录结构，先定位 |
| `read_section` | 按关键词取某一章正文 |
| `save_report` | 取 Markdown 全文下载链接（10 分钟有效） |

正文默认不进对话上下文——`save_report` 返回的是给用户点的下载链接，AI 不需要抓取全文；确实要读正文用 `read_section`。

详细参数见 [WorkBuddy 连接器 SKILL.md](../connectors/workbuddy/SKILL.md)。
