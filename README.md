# Agent Teamwork Prompts

面向多 Agent 本地同工作区（如 Codex + Antigravity）及跨窗口接力的轻量协作提示词与模板：两份角色提示词 + 三份仓库 Markdown 文件，形成 **「定方案 → 确认 → 单主题实现 → 独立复查 → 返工或交付」** 闭环。

| 角色 | 默认负责 |
| --- | --- |
| [Agent A](prompts/agent-a.md) | 需求对齐、架构方案与**独立复查把关**。方案未确认前不派发实现；**严禁自审**，复查时分开核对暂存区与工作区、读未跟踪文件并对齐 `HEAD` 复跑关键检查，通过必须绑定实际核对对象。 |
| [Agent B](prompts/agent-b.md) | 按已确认方案**专注实现、自测与返工修复**。严格聚焦单主题，优先复用现有实现，提交与提 PR 前核对暂存内容与分支实际差异。 |

角色可按需互换（即使互换实现职责，复查也必须由未参与该实现的一方执行）。提示词定义默认分工，具体由你本轮消息中的任务决定。

## 本地同工作区协作闭环

```text
Agent A（对齐目标/范围/验收/架构）
   │  写入 PROJECT.md + HANDOFF.md
   ▼
用户确认方案（未确认不实现）
   │  复制 A 生成的派活指令（首句声明 Agent B）
   ▼
Agent B（核实源码 → 单主题实现 → 实测 → 核对 git diff --cached）
   │  更新 HANDOFF.md（切回下一棒为 A、重置为待复查），附复查指令
   ▼
Agent A（独立复查：git status -uall + 读新文件 + 分查 diff --cached 与 diff + 对齐 HEAD 复跑）
   ├── 需返工（写明阻塞项/建议项）──▶ Agent B 修复（保留记录并重置待复查）──▶ 再次复查
   └── 通过（仅绑定实际核对的快照或已生成提交；缺口须用户确认并保留部分验证）
         └──▶ 核对最终分支 git diff <base>...HEAD ──▶ 用户确认后 push / 提 PR
```

> **同工作区串行红线**：不要让两个 Agent 同时修改同一工作区，避免互相覆盖未提交改动。

### 接手 Agent 怎么知道自己是 A 还是 B？

按以下**三层严格优先级**判定，绝不打架：

1. **本轮明确派活最高优先**：你在消息正文或「本轮任务」末尾明确指定的角色与任务，直接**覆盖角色模板默认值和旧交接**（若交接文档停在旧状态，顺带提醒过期即可；仅触碰硬红线时才停下确认）。
2. **仅粘贴角色模板且未改派角色**：按模板默认角色结合交接中的阶段执行；若模板默认值与交接里的「下一棒接手角色」不一致，先提醒并向你确认再动手。
3. **既未明确派活也未粘贴角色模板**（如只说“按交接接着做”）：直接按交接文档顶部「下一棒接手角色」与「当前阶段」认领；仅当该处为空或角色与阶段自相矛盾时先问你再动手。

## 放到你的项目里

1. **自有项目（协作文档随仓库维护）**：把 [`templates/`](templates/) 下的 [`AGENTS.md`](templates/AGENTS.md)、[`PROJECT.md`](templates/PROJECT.md) 和 [`HANDOFF.md`](templates/HANDOFF.md) 复制到目标项目根目录（已有同名文件时按结构合并，保留原规则）。
2. **给外部或开源仓库提 PR（协作文档不入库）**：先检查目标仓库是否已跟踪同名文件，再按情况处理：
   - **上游未跟踪** `AGENTS.md` / `PROJECT.md` / `HANDOFF.md`：复制到根目录后写入本地 `.git/info/exclude`（仅对未跟踪文件且仅对本机生效，不改 `.gitignore`）。
   - **上游已跟踪**同名文件（例如上游自带 `AGENTS.md`）：**严禁修改或暂存上游文件**；遵守上游原规范，将个人协作文档命名为根目录 `LOCAL_AGENTS.md`、`LOCAL_PROJECT.md`、`LOCAL_HANDOFF.md` 后写入 `.git/info/exclude`（或放到外层工作区目录并在派活指令中写明路径），绝不使用 `git add -f`。**两个角色提示词已内置自动识别规则，多份交接同时存在时，本轮唯一读写的决策/交接文档按「派活指定路径 > 根目录 `LOCAL_*.md` > 根目录默认文件」选定（先遵守上游 `AGENTS.md` 且绝不修改上游已跟踪文件）。**

```powershell
# 示例 A：上游未跟踪根目录三份文件时（前导 / 仅匹配仓库根目录，不影响子目录同名文件）
Add-Content .git/info/exclude "`n/AGENTS.md`n/PROJECT.md`n/HANDOFF.md"

# 示例 B：上游已跟踪同名文件时（使用根目录 LOCAL_ 前缀避免冲突与污染）
Add-Content .git/info/exclude "`n/LOCAL_AGENTS.md`n/LOCAL_PROJECT.md`n/LOCAL_HANDOFF.md"
```

> 两道防线：`git commit` 前必须看 `git status -uall`、`git diff --cached --stat` 并复核 `git diff --cached` 实际内容；`git push` / `gh pr create` 前必须核对 `git diff --stat <base>...HEAD` 与 `git diff <base>...HEAD` 实际内容。

3. 打开 A 或 B 的窗口，粘贴对应的 [`Agent A 提示词`](prompts/agent-a.md) 或 [`Agent B 提示词`](prompts/agent-b.md)，并在末尾附上本轮任务（若文档在外层目录，顺手写明路径）。
4. 跨网页窗口或不同机器接力时，同步工作区/分支，或在聊天中一并提供三份 Markdown 文档与相关改动。

## 三份文件各自管什么

| 文件 | 设计意图与内容 | 更新时机 |
| --- | --- | --- |
| [`AGENTS.md`](templates/AGENTS.md) | 分为**第一部分：多 Agent 协作区**（默认与 `LOCAL_*.md` 发现规则、三层角色优先级、串行接力、4 态独立状态、分查暂存/工作区与对齐 `HEAD` 复跑规则、本机避坑）与**第二部分：GitHub 提交与开源协作区**（单主题小步 PR、推送红线、同名文件不污染规则、两道内容自检）。 | 协作规则或本机避坑变动时 |
| [`PROJECT.md`](templates/PROJECT.md) | 长期有效的目标、验收条件、已确认架构（独立记录设计/实现/验证/复查 4 态，写明部分验证缺口）、区分「已复现 / 待复现」的问题清单、运行验证入口。 | 目标或架构决策变动时 |
| [`HANDOFF.md`](templates/HANDOFF.md) | 顶部标明上下棒角色与当前阶段、本轮单主题目标、实测命令与结果、按轮追加的独立复查与返工记录（绑定实际核对对象，新改动立即失效）、首句带角色声明的派活指令。 | 每轮交接、复查、提交或返工时 |

## 直接派活示例

在 A 的窗口粘贴 [`prompts/agent-a.md`](prompts/agent-a.md)，末尾附上：

> 先核对本仓库的设置页和存储模块，梳理“设置导出”的单主题范围、验收条件与接口方案，写入 PROJECT.md 与 HANDOFF.md，等我确认后再给 B 派活。

方案确认后，复制 A 生成的指令（首句已声明“你是本轮的 Agent B”），在 B 的窗口粘贴 [`prompts/agent-b.md`](prompts/agent-b.md) 接着做；B 完成后，复制 B 生成的复查指令回给 A 独立核对。查看完整四轮闭环演示：[设置导出四轮交接与返工示例](examples/settings-export.md)。
