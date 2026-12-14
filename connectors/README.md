# 已上架连接器

这是发布到 WorkBuddy 和豆包市场的连接器配置副本，供参考和接入示例使用。**密钥字段已脱敏**（`client_secret` 换成 `YOUR_CLIENT_SECRET`），直接拿去用不会生效——正式使用请到对应市场安装官方连接器。

## WorkBuddy

两个连接器都是 OAuth 认证版（`auth_mode: server-side`），`source` 不同：

| 连接器 ID | `source` | 说明 |
| --- | --- | --- |
| `oc_f3262058559b3651` | `caibao-md-oauth` | 主入口，工具前缀 `mcp__caibao-md-oauth__*` |
| `oc_550127a63f49ca79` | `caibao-md` | 第二个入口，工具前缀 `mcp__caibao-md__*` |

到 WorkBuddy 连接器市场搜「拆报」一键安装，无需手动配这些文件。

- `connector-meta.json` — 连接器元数据（已脱敏）
- `mcp.json` — MCP 服务端点
- `SKILL.md` — 工具说明与调用规则
- `icon.svg` — 图标

## 豆包

- `plugin.json` — 插件元数据
- `mcp.json` — MCP 服务端点
- `SKILL.md` — 工具说明
- `plugin-icon.png` / `assets/icon.png` — 图标

到豆包搜索「拆报」安装官方插件。Skill 内部目录名沿用 `yidubao-reports`（平台唯一标识，对外显示为「拆报」）。
