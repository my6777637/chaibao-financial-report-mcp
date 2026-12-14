# MCP 接入指南

拆报是标准 MCP 服务（streamable HTTP + OAuth），服务端点：

```
https://www.caibaomd.cn/api/v0.1/mcp.php
```

## WorkBuddy

连接器市场直接搜「拆报」，点安装即可，不用手动配。首次连接会打开浏览器授权。

手动配置：MCP 服务管理 → 添加 MCP → 粘贴下方 JSON → 保存 → **完全退出软件再重开** → 在列表里点「信任」。

```json
{
  "mcpServers": {
    "拆报": {
      "url": "https://www.caibaomd.cn/api/v0.1/mcp.php"
    }
  }
}
```

已有其他 MCP 配置时不要整份替换，用配置合并器或手动合并。

## 豆包

搜索「拆报」安装官方插件即可。

## Claude Desktop

编辑配置文件：

- macOS：`~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows：`%APPDATA%\Claude\claude_desktop_config.json`

填入：

```json
{
  "mcpServers": {
    "拆报": {
      "type": "streamableHttp",
      "url": "https://www.caibaomd.cn/api/v0.1/mcp.php"
    }
  }
}
```

完全退出再启动，输入框右侧出现工具图标即成功。

## Cherry Studio

设置 → MCP 服务器 → 添加 → 类型选 `streamableHttp` → 名称填 `拆报` → URL 填服务端点 → 保存并打开开关，出现绿点即成功。三端操作一致。

## Trae

设置 → MCP → 添加 MCP 服务器 → 手动配置 → 粘贴下方 JSON → 保存，列表显示已连接即可。

```json
{
  "mcpServers": {
    "拆报": {
      "type": "streamableHttp",
      "url": "https://www.caibaomd.cn/api/v0.1/mcp.php"
    }
  }
}
```

## 通用 / 其他

任何支持 MCP 的客户端：选 `streamableHttp` 类型填上面的 URL；只能填 JSON 的用这份：

```json
{
  "mcpServers": {
    "chaibao": {
      "type": "streamableHttp",
      "url": "https://www.caibaomd.cn/api/v0.1/mcp.php",
      "timeout": 30000
    }
  }
}
```

## DeepSeek Harness (dsh)

dsh 用 YAML patch 层配置。在意密钥不要落盘的话，用环境变量 + `!!js` 读取：

```yaml
- insert:
    - id: mcp-chaibao
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: chaibao
        transport: streamable-http
        url: 'https://www.caibaomd.cn/api/v0.1/mcp.php?key=YOUR_KEY'
```

工具加载是异步的，等 `mcp__chaibao__*` 出现在工具列表后再提问。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 配完没工具 | 完全退出客户端再重开（只关窗口不生效） |
| 首次调用慢（6–9 秒） | 本地无缓存，正在从上游取；同一份二次调用秒回 |
| 链接打不开 | `save_report` 的链接 10 分钟有效，重新调用 |
| 查不到公司 | A 股用 6 位数字（如 `600036`），港股 5 位（`00700`），美股 ticker（`AAPL`） |
| 额度用尽 | 工具返回提示和升级链接，登录官网查看用量 |
