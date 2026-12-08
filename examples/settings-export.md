# 示例 · 桌面应用导出设置（四轮闭环）

以下是虚构项目的完整闭环演示（聚焦本地同一工作区，如 Codex + Antigravity 串行接力）。本示例假设向外部仓库提 PR，根目录的 `AGENTS.md`、`PROJECT.md`、`HANDOFF.md` 与 `MEMORY.md` 均未跟踪且已加前导 `/` 写入本地 `.git/info/exclude`（因此更新交接或项目记忆不会改动业务提交哈希）。

## 第一轮 · Agent A 按需读 `MEMORY.md` 定需求与架构，等用户确认后交接

这是一个新开窗口，用户让 Agent A 先读 `MEMORY.md` 快速掌握项目背景、目录与技术栈，再梳理“设置导出”需求并给出方案。A 核对设置页与偏好存储，确认尚无导出入口后，与用户对齐目标并写入 `PROJECT.md`：

> - **单主题目标与验收**：从设置页导出主题和语言为 JSON。用户可选保存路径；取消时不生成文件；写入失败时显示错误提示；导出内容仅包含主题与语言两项。
> - **方案与复用**：在 `src/settings/page.ts` 增加触发入口，独立序列化函数读取 `src/settings/store.ts` 的主题和语言，文件写入复用 `src/platform/files.ts`。采用独立序列化函数便于单独单测校验字段。
> - **状态分层**：`设计状态：方案已确认` / `实现状态：未实现` / `验证状态：未验证` / `复查状态：待复查`

A 更新 `HANDOFF.md` 顶部（`上一棒角色：Agent A`、`下一棒接手角色：Agent B（专注实现与自测）`、`当前阶段：待实现`），并在回复末尾给出首句声明角色的派活指令：

> 你是本轮的 Agent B（专注实现与自测）。请按 [Agent B 提示词](../prompts/agent-b.md) 接手：读取根目录三件套并核对 `feat/settings-export` 分支，按 `PROJECT.md` 已确认方案实现设置导出，跑通单测并检查 `git status -uall` 与 `git diff`，完成后更新 `HANDOFF.md`。

## 第二轮 · Agent B 单主题实现与自测

用户把指令发给 Agent B。B 依次读完三件套（本轮已有明确入口，**跳过读取 `MEMORY.md` 以节省 Token**）并核对顶部接手角色与 `src/settings/page.ts`、`src/platform/files.ts`，聚焦本轮范围完成实现，未改动无关模块。B 将 `PROJECT.md` 更新为 `实现状态：已实现` / `验证状态：部分验证（桌面点击未测）`，并在 `HANDOFF.md` 更新顶部（`上一棒角色：Agent B`、`下一棒接手角色：Agent A（独立复查）`、`当前阶段：待独立复查`、`当前复查状态：待复查`）：

> - **已完成与路径**：修改 `src/settings/page.ts`、`src/settings/export.ts`；新增未跟踪文件 `tests/settings-export.test.ts`。
> - **实测验证**：
>   - 已通过：`npm test -- settings-export`（正常导出与取消路径 2 项通过）。
>   - 未运行：真实桌面窗口点击未启动（无桌面环境）。
> - **下一棒派活指令**：你是本轮的 Agent A（独立复查）。请运行 `git status -uall`、直接阅读新增测试文件并分开核对 `git diff --cached` 与 `git diff`，对照 `PROJECT.md` 验收条件进行独立复查。

## 第三轮 · Agent A 独立复查（发现阻塞项，打回返工）

用户切换到 Agent A 复查（常规复查同样**跳过读取 `MEMORY.md` 以节省 Token**）。A **不轻信交接自述**，运行 `git status -uall`、`git diff --cached`、`git diff` 并逐行阅读未跟踪文件 `tests/settings-export.test.ts`，独立复跑 `npm test -- settings-export`，发现 `src/settings/page.ts` 捕获写入异常后只写了 `console.error`，没有调用界面错误提示，不满足“写入失败时显示错误提示”的验收条件。

A 更新 `HANDOFF.md` 顶部为 `上一棒角色：Agent A`、`下一棒接手角色：Agent B（返工修复）`、`当前阶段：待返工修复`、`当前复查状态：需返工`，保留 B 的实测记录，并在轮次记录下追加：

> #### 第 1 轮复查
> - **核对命令与 diff 范围**：`git status -uall` + `git diff --cached`（空）+ `git diff`（`src/settings/page.ts`、`src/settings/export.ts`）+ 审阅未跟踪文件 `tests/settings-export.test.ts`；独立复跑 `npm test -- settings-export`。
> - **复查结论**：`需返工`
> - **阻塞项（必改）**：`src/settings/page.ts` 写入失败分支未弹出界面错误提示，且 `tests/settings-export.test.ts` 未覆盖写入失败用例；桌面实测缺口待确认或补齐。
> - **建议项（可选）**：`src/settings/export.ts` 导出的 JSON 可补 `2` 空格缩进方便阅读（非阻塞）。
> - **下一棒派活指令**：你是本轮的 Agent B（返工修复）。请仅针对 `HANDOFF.md` 第 1 轮复查的阻塞项修改代码并补测，保留复查记录、追加返工回应并将 `当前复查状态` 重置为 `待复查`。

## 第四轮 · B 返工提交 → 新窗口 A 在同一提交上实测复查 → 核对最终分支

Agent B 仅针对阻塞项补齐错误提示与失败场景单测，复跑 `npm test -- settings-export`（3 项全过）。在用户确认创建本地提交前，B 运行 `git status -uall`、`git diff --cached --stat` 并复核 `git diff --cached` 实际内容，确认只含业务代码与单测（三份协作文档已被 `.git/info/exclude` 排除），经用户确认后生成本地提交 `a1b2c3d`。随后 B 保留 `第 1 轮复查` 原记录，在其下追加 `#### 第 1 轮返工回应`（注明提交 `a1b2c3d`、3 项单测通过及桌面点击未跑），并更新 `HANDOFF.md` 顶部为 `上一棒角色：Agent B`、`下一棒接手角色：Agent A（独立复查）`、`当前阶段：待独立复查`、`当前复查状态：待复查`，在派活指令写明：

> 你是本轮的 Agent A（独立复查）。请读取根目录 `AGENTS.md`、`PROJECT.md`、`HANDOFF.md`，对 `feat/settings-export` 分支已生成的提交 `a1b2c3d` 做独立复查。

新窗口的 Agent A 接手后，从根目录三件套恢复上下文（**虽为新窗口，但三件套已完整提供分支、提交与验收条件，复查阶段跳过读取 `MEMORY.md` 以省 Token**），并按序核实：
1. 运行 `git rev-parse --short HEAD` 确认当前检出提交**正是 `a1b2c3d`**；
2. 运行 `git status -uall`、`git diff --cached`、`git diff` 确认工作区与暂存区均无未提交代码修改或未跟踪业务文件；
3. 运行 `git diff --stat main...a1b2c3d` 与 `git diff main...a1b2c3d` 逐行审阅全部实际入库改动；
4. 在已确认检出 `a1b2c3d` 的干净工作区上独立复跑 `npm test -- settings-export`（3 项全过，**直接证明测试跑在被审提交 `a1b2c3d` 上**）。

针对“真实桌面点击未运行”这一关键验收缺口，A 询问用户后，**用户明确知情并确认改由本机桌面人工补验**。A 更新本地排除的 `PROJECT.md`（保持 `验证状态：部分验证（桌面点击待本机人工核验）`、`复查状态：已通过（附用户确认的未验证缺口，对应提交 a1b2c3d）`）与 `HANDOFF.md`：顶部全部同步更新为 `上一棒角色：Agent A（独立复查）`、`下一棒接手角色：用户（确认后推送 / 提 PR，无待接手 Agent）`、`当前阶段：可提交交付`，把 `当前复查状态` 标为 `通过（附用户确认的未验证缺口）`、`当前结论对应改动范围` 绑定 `分支 feat/settings-export 提交 a1b2c3d`，追加 `#### 第 2 轮复查` 记录上述 `git rev-parse`、干净工作区状态与复跑结果，并将 `下一棒派活指令` 清空为 `无（等待用户确认后执行推送与提 PR）`。同时，A 在本地排除的 `MEMORY.md` 末尾精炼追加 2 行里程碑记忆（记录设置导出复用 `src/platform/files.ts` 及采用独立序列化函数的设计理由，附提交 `a1b2c3d`），供后续新对话按需读取。

最后准备推送与提 PR 前，核实 `git rev-parse --short HEAD` 仍为 `a1b2c3d`、`git diff --stat main...HEAD` 与 `git diff main...HEAD` 与获准提交 `a1b2c3d` 完全一致（协作文档与 `MEMORY.md` 均未进入提交），再基于实测证据起草 PR 说明（如实写明已跑单测与未跑桌面实测），等用户确认后执行推送。
