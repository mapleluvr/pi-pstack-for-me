# Pi Host & Ecosystem Adapter (`pi-pstack-for-me`)

本文档为 `pi-pstack-for-me` 中保留的上游 `pstack` 原稿正文提供统一的 Pi 运行时映射与生态边界说明。各 skill 的上游正文均按原样保留；当正文出现 Cursor 专属路径、子 Agent 原语或与现有包相邻的概念时，按以下映射执行。

## 1. Cursor 原语 → Pi 运行时映射

| 上游原稿术语 / 路径 | Pi 对应机制 | 说明 |
| :--- | :--- | :--- |
| `Task` (`generalPurpose` / `readonly: true`) | `pi-subagents`（`scout` / `worker` / `reviewer`） | 按 `~/.pi/agent/settings.json` 中的 `subagents.agentOverrides` 分派；不读取 `~/.cursor/rules/pstack-models.mdc` |
| 跨厂商交叉评审（`show-me-your-work`） | `pi-subagents` 调度异构模型 `reviewer` | 例如主流程用 GPT 系列时，评审用 Gemini / Claude 等另一厂商模型 |
| 提及 `poteto-mode` Subagents 章节 | 忽略，改用上述 `pi-subagents` 默认映射 | 本包刻意不收录 `poteto-mode` |
| `.cursor/skills/verify-<app>/` | `.agents/skills/verify-<app>/` | Pi 原生自动扫描 `.agents/skills/`（备选 `.pi/skills/`） |
| `~/.cursor/projects/<slug>/agent-transcripts/` | `~/.pi/agent/sessions/` | 仅检索当前工作区对应的 session `.jsonl`，禁止跨无关工作区全局扫描 |
| UI / 桌面 / 浏览器驱动（`create-verification-skill`） | `ego-browser`、`cu-automation`、`visual-primitives` | Web 优先 `ego-browser`，Windows GUI 优先 `cu-automation`，视觉取证配合 `visual-primitives` |
| 代码架构 / 调用链探索（`how`） | `pi-lens`（LSP / AST-grep）+ `scout` | 结合符号导航与只读探索提升准确率 |
| 链接实链核验（`reframe`） | 会话内可用的网络检索或 `ego-browser` | 无法联网核验时明确标出未确认引用，不伪造引证 |

## 2. 与 Pi 已有工程生态的分工边界

`pi-pstack-for-me` 只承担**纯增量工程辅助工具**角色，不替代现有任何核心工作流：

| 已有资产 / 包 | 现有核心职责 | `pi-pstack-for-me` 的协同定位 |
| :--- | :--- | :--- |
| **`Ockle`** | 内环方法核心（`test-driven-development`、`systematic-debugging`、`receiving-code-review`） | 完全保留 `Ockle`；`blast-radius` 与 `benchmark-checklist` 作为交付前的实证与基准审计补充 |
| **`alphaworld-swe` + `state-evo`** | 0→1 设计演进与持续状态文档（`docs/OVERVIEW.md`、`docs/state/`、`docs/changes/`） | 上游概念期用 `reframe` → `sharpen` 定名压深后再写入 `state-evo`；接手老代码时用 `why` 补齐缺失历史；`correct` 与 `show-me-your-work` 不取代 `docs/state/` 与 `docs/changes/` |
| **`pi-adversarial-review`** | A/B 收敛-发散双人对抗评审（可质疑高层前提） | 独立保留；已排除 `interrogate` 以避免范式冲突 |
| **`pi-subagents`（含 `council-mode`）** | 异步工作流编排与多轮只读顾问委员会 | 作为本包内多 Agent 能力的底层执行器 |
| **`visual-primitives` + `cu-automation` + `ego-browser`** | 确定性像素裁剪/标注/Masked Diff 与桌面/浏览器自动化 | 作为 `create-verification-skill` / `maintain-verification-skill` 的优先驱动后端 |
| **`creatorskill`** | 轻量级 SKILL / Prompt 脚手架生成 | 保持日常脚手架地位；`create-verification-skill` 与 `create-formal-verification-skill` 专用于项目级自动化/形式化验证技能生成 |
| **`~/.pi/agent/APPEND_SYSTEM.md`** | 中文技术混排、Scenario-Grounded 分层汇报与风格规范 | 中文或内部交付优先遵守 `APPEND_SYSTEM.md`；`unslop` / `technical-writing` 的英文细则仅作用于英文对外文档、RFC 与 PR/Commit |
