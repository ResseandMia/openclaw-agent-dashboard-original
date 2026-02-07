---
name: openclaw-agent-dashboard
description: Full-featured glassmorphic agent management dashboard for OpenClaw with task kanban boards, document editor, API monitoring, real-time agent tracking, and server metrics. Use when user needs to visualize and manage OpenClaw agents, tasks, sessions, and system metrics through a web interface.
---

# OpenClaw Agent Dashboard

完整的 OpenClaw 管理仪表板，提供任务看板、文档编辑、API监控、Agent追踪和服务器指标。

## 功能

### Agent Dashboard (`agent-dashboard.html`)

- **任务管理** - 列表和看板视图，支持拖拽、状态筛选、优先级标签
- **文档编辑器** - Markdown 编辑器，支持实时预览和附件
- **API 监控** - 11个集成接口的可视化卡片
- **Agent 日志** - 实时日志流，支持级别筛选和会话追踪
- **活跃会话面板** - 运行中会话列表，显示类型和 token 使用量

### Server Monitor (`server-monitor.html`)

- **系统指标** - CPU/内存/磁盘/网络实时监控
- **历史图表** - Canvas 绘制的 5 分钟趋势图
- **进程列表** - 按 CPU/内存排序的进程表
- **自动刷新** - 每 5 秒轮询 `/metrics` 端点

## 使用方式

### 本地预览

```bash
cd ~/.openclaw/workspace/skills/openclaw-agent-dashboard
python3 -m http.server 8080
```

访问: http://localhost:8080/agent-dashboard.html

### 部署到 Vercel

```bash
cd ~/.openclaw/workspace/skills/openclaw-agent-dashboard
npx vercel --prod
```

### 集成到 OpenClaw

复制到 OpenClaw 控制 UI 目录:
```bash
cp agent-dashboard.html ~/openclaw/dist/control-ui/
cp server-monitor.html ~/openclaw/dist/control-ui/dashboard.html
```

## API 端点

| 端点 | 用途 |
|------|------|
| `GET /tasks` | 获取任务列表 |
| `POST /tasks` | 创建新任务 |
| `PATCH /tasks/:id` | 更新任务 |
| `GET /files` | 列出文档 |
| `GET /agents` | Agent 状态 |
| `GET /skills` | 可用技能 |
| `GET /metrics` | 系统指标 |

## 文件结构

- `agent-dashboard.html` - 主仪表板
- `server-monitor.html` - 服务器监控
- `api-server.js` - API 服务器示例
- `tasks.json` - 示例任务数据
- `screenshots/` - 截图
- `attachments/` - 附件

## 作者

**Abo-Elmakarem Shohoud**
- Portfolio: https://abo-elmakarem.netlify.app
- GitHub: https://github.com/karem505

## 许可证

MIT
