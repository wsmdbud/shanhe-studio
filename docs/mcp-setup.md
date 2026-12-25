# 标准本地画布 MCP 接入指南（`shanhe`）

山河短剧工作室在本地运行时会启动标准 HTTP MCP 服务（固定服务名 `shanhe`），允许外部 Agent 客户端（如 Claude Desktop、Cursor、Codex、WorkBuddy 等）在授权范围内读写当前剧目的剧本、角色资产、无限画布节点与分镜预检。

> 完整专题介绍见官网：[https://shanhe.narratcore.com/features/canvas-mcp](https://shanhe.narratcore.com/features/canvas-mcp)

## 1. 获取你的本机 MCP 地址与会话令牌

1. 启动 `山河.exe`，点击左下角 **「设置与模型」→「Agent · MCP」**；
2. 确认「本地 MCP 服务」开关处于开启状态；
3. 页面会展示你本机当前监听地址（形如 `http://127.0.0.1:<端口>/mcp`）以及「一键复制标准引导语 / CLI 命令 / JSON 配置」。

## 2. 通用 JSON 配置示例

> 请将 `<PORT>` 和 `<SESSION_TOKEN>` 替换为软件「设置与模型 → Agent · MCP」页面显示的值，切勿将本机会话令牌提交到任何公开仓库。

```json
{
  "mcpServers": {
    "shanhe": {
      "type": "http",
      "url": "http://127.0.0.1:<PORT>/mcp",
      "headers": {
        "Authorization": "Bearer <SESSION_TOKEN>"
      }
    }
  }
}
```

## 3. 安全边界说明

- **仅监听本机回环地址** `127.0.0.1`，不向公网暴露；
- **校验 Host 与会话令牌**，防止网页跨站调用；
- **不开放你的 API 密钥、软件设置或越界磁盘目录**；
- 涉及付费生图 / 生视频与修改项目原始资料的写操作，均保留**作者界面确认关口**。
