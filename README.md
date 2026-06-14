# 大渔任务追踪 · CEO 指挥中心

纯前端任务管理工具，面向大渔团队日常任务下达、跟踪、常规打卡与工作流洞察。口语化输入自动识别负责人、业务线与截止日期。

## 启动方式

```bash
cd /Users/jamiemacmini/.openclaw/workspace/Dayu-AgentSkills/04-工具和应用/task-tracker
npx serve . -l 3847
```

也可直接用浏览器打开 `index.html`（`file://` 协议）。

访问地址：[http://localhost:3847/](http://localhost:3847/)

## 数据存储

所有数据保存在浏览器 **localStorage**，键名如下：

| 键名 | 内容 |
|------|------|
| `dayu_tasks` | 任务列表 |
| `dayu_projects` | 业务线配置 |
| `dayu_routines` | 常规任务 |
| `dayu_routine_checks` | 常规打卡记录 |

应用还会维护镜像键（`__mirror`、`__last_good`）与本地历史快照，用于主存储损坏时自动恢复。

**重要：** localStorage 按 **origin**（协议 + 域名 + 端口）隔离。换目录、换端口或 `file://` 与 `http://localhost` 之间切换，数据**不会**自动共享。迁移环境后请用导出/导入备份。

## 导出与恢复备份

顶部工具栏提供两个按钮：

- **💾 导出备份** — 将当前全部本地数据打包为 JSON 文件下载（文件名含时间戳）
- **♻ 恢复备份** — 选择之前导出的 JSON 文件，确认后覆盖当前本地数据

建议在大版本迁移、换浏览器或清缓存前先导出一份备份。恢复前也可先导出当前数据以防误操作。

## 技术栈

纯 HTML / CSS / JavaScript，无构建步骤，无后端依赖。
