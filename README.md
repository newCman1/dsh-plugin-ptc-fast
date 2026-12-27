# dsh-plugin-ptc-fast

面向 [DeepSeek Harness (`dsh`)](https://github.com/deepseek-ai/deepseek-harness) 的精简 `PTC Fast` 预设插件：保留 `reasoningEffort: high` 与核心研发/PTC 能力，去掉拖慢节奏的常驻行为指令，不改动内置 `ptc` / `standard` 预设。

## 保留与裁剪

- **保留**：`tool-registry-ptc` (`run_code`)、`bash/pwsh`、`fs`、`fs-search`、`jobs`、`web`、`ask-user`、`plan-mode`、`skill`（排除 `official-plugins` / `personalized-pages`）、`subagent` + `subagent_fork`、`command-goal` + `tool-goal`（仅响应用户显式 `/goal`，禁止模型自行推断创建）、`document`、`present`、`cordis`、`plugin-manager`。
- **上下文策略**：`compaction-basic` (`thresholdRatio: 0.55`) + `tool-result-pruner` (`8192 / 4096 / 1024`)。
- **移除**：`progress-updates`、`tool-schedule`、`tool-todo`（需要时可随时切回内置 `ptc`）。

## 实测对比

同模型 `deepseek-v4.1-flash` + `high` 思考，独立 `bwrap` 沙箱防作弊评测：

| 维度 | PTC Fast (`high`) | 原版 PTC (`high`) | 改进 |
| :--- | :---: | :---: | :---: |
| 首步 System Prompt | **7.6K tok** | 9.0K tok | **-15.6%** |
| 5 道多语言综合题（50 断言） | **50/50** · **187.1s** | 50/50 · 326.4s | **快 42.7%** |
| 真实 C++11/Qt 仓库 3 题（34 断言） | **34/34** · 697.9s | 34/34 · 693.8s | 持平（新功能 S1 快 23.6%） |
| 真实前端 DSH 插件从零实现（10 单测） | **9/10** · **1648.3s** | 8/10 · 1905.8s | **+10% 通过率 · 快 13.5%** |
| **总通过率** | **93 / 94 (98.9%)** | 92 / 94 (97.9%) | **+1.0%** |

## 安装

```bash
# 方式一：一键安装为 DSH 插件（推荐）
dsh plugin add github:newCman1/dsh-plugin-ptc-fast

# 方式二：手动合并 cordis.patch.yml 到 ~/.dsh/profiles/web/cordis.patch.yml 后校验
dsh --profile web --dump-config
```

可选：参考 [`AGENTS.example.md`](./AGENTS.example.md) 配置 `~/.dsh/AGENTS.md`。

## License

MIT
