# dsh-plugin-ptc-fast

面向 [DeepSeek Harness (`dsh`)](https://github.com/deepseek-ai/deepseek-harness) 的 **`PTC Fast`** 预设插件包。

核心目标：**在不降低推理深度（保持 `reasoningEffort: high`）的前提下**，剔除原版 `PTC` 中会注入常驻行为规则或诱发多余轮次的模块，保留全部核心编码、PTC 脚本执行、子代理、文档、演示与插件管理能力，同时不修改内置的 `standard` 与 `ptc` 预设。

## 设计与裁剪清单

### 保留的能力
- **PTC 沙箱编排**：`tool-registry-ptc`（完整保留 `run_code` 及并发工具调用）
- **核心研发工具**：`tool-bash` / `tool-pwsh`、`tool-fs`、`tool-fs-search`、`tool-jobs`、`tool-web`、`tool-ask-user`
- **子代理完整能力**：`tool-subagent`（`subagent`）、`tool-subagent-fork`（`subagent_fork`）、`tool-subagent-control`
- **Skills 与 Plan 模式**：`skill-filesystem`、`tool-skill`（排除 `official-plugins` 与 `personalized-pages`）、精简版 `plan-mode`
- **无提示词噪音的实用工具**：`tool-document`（读 PDF/Office）、`present`（Web UI 展示）、`tool-cordis`、`tool-plugin-manager`
- **更早的上下文瘦身**：`compaction-basic`（`thresholdRatio: 0.55`）+ `tool-result-pruner`（`thresholdChars: 8192`，头 `4096` / 尾 `1024`）

### 移除的拖慢项（相比内置 `ptc`）
- `progress-updates`：向 `systemPrompt` 注入周期性汇报指令，易打断执行并拉长输出
- `tool-goal` / `command-goal`：向 `systemPrompt` 注入长跑循环规则，易把常规任务拉长
- `tool-schedule`：注入定时任务规则与大型调度 schema
- `tool-todo`：容易在任务起止诱发 2~4 次额外的待办维护轮次

> 内置 `ptc` 与 `standard` 预设完整保留，需要定时任务或 `/goal` 长跑时可随时在界面切换回去。

## 实测对比（同模型 `deepseek-v4.1-flash` + `high` 思考，内核 `bwrap` 隔离）

| 维度 | PTC Fast (high) | 原版 PTC (high) |
| :--- | :---: | :---: |
| 5 道多语言综合题（50 断言） | **50/50** · **187.1s**（快 42.7%） | 50/50 · 326.4s |
| 真实 C++11/Qt 仓库 3 道难题（34 断言） | **34/34** · 697.9s | 34/34 · 693.8s |
| 真实前端 DSH 插件从零实现（10 项源码单测） | **9/10** · **1648.3s** | 8/10 · 1905.8s |
| **总通过率** | **93 / 94 (98.9%)** | 92 / 94 (97.9%) |

## 安装方式

### 方式一：作为 DSH Bundle 插件一键安装（推荐）

```bash
dsh plugin add github:newCman1/dsh-plugin-ptc-fast
```

### 方式二：手动合并到 Profile 补丁

将本仓库中的 `cordis.patch.yml` 内容合并到 `~/.dsh/profiles/web/cordis.patch.yml`，并用以下命令校验：

```bash
dsh --profile web --dump-config
```

### 可选：配套精简 `AGENTS.md`

参考 [`AGENTS.example.md`](./AGENTS.example.md) 写入 `~/.dsh/AGENTS.md`。

## License

MIT
