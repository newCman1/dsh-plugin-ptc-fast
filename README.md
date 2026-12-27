# dsh-plugin-ptc-fast

面向 [DeepSeek Harness (`dsh`)](https://github.com/deepseek-ai/deepseek-harness) 的精简 `PTC Fast` 预设插件：保留 `reasoningEffort: high` 与核心研发/PTC 能力，去掉拖慢节奏的常驻行为指令，不改动内置 `ptc` / `standard` 预设。

## 保留与裁剪

- **保留**：`tool-registry-ptc` (`run_code`)、`bash/pwsh`、`fs`、`fs-search`、`jobs`、`web`、`ask-user`、`plan-mode`、`skill`（排除 `official-plugins` / `personalized-pages`）、`subagent` + `subagent_fork`、`document`、`present`、`cordis`、`plugin-manager`。
- **上下文策略**：`compaction-basic` (`thresholdRatio: 0.55`) + `tool-result-pruner` (`8192 / 4096 / 1024`)。
- **移除**：`progress-updates`、`tool-goal` / `command-goal`、`tool-schedule`、`tool-todo`（需要时可随时切回内置 `ptc`）。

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
