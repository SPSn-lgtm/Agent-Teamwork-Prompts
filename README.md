# Agent Teamwork Prompts

中文 | [English](README.en.md)

面向多 Agent 本地同工作区（如 Codex + Antigravity）及跨窗口接力的轻量协作提示词与模板：两份角色提示词 + 三份常规协作文件 + 一份**按需读取的项目记忆模板（[`MEMORY.md`](templates/MEMORY.md)）**，形成 **「定方案 → 确认 → 单主题实现 → 独立复查 → 返工或交付」** 闭环。

## 快速上手（3 步下载使用）

全仓库为纯 Markdown 文件，零依赖，3 步即可在任意项目跑起来：

1. **下载本仓库**：在 GitHub 页面点击 `Code` → `Download ZIP` 解压，或直接克隆：
   ```bash
   git clone https://github.com/SPSn-lgtm/Agent-Teamwork-Prompts.git
   ```
2. **放入目标项目**：先检查目标仓库根目录是否已有（或被上游 Git 跟踪了）同名的 `AGENTS.md`、`PROJECT.md`、`HANDOFF.md` 或 `MEMORY.md`，再按情况复制 [`templates/`](templates/) 下的模板——自有项目直接放入根目录（已有同名文件按结构合并）；给外部/开源仓库提 PR 且不想入库时，未跟踪的同名文件放根目录，**凡上游已跟踪任意同名文件则绝不覆盖或修改上游文件**，须改用根目录 `LOCAL_` 前缀（或外层目录）并按下方「[放到你的项目里](#放到你的项目里)」写入本地 `.git/info/exclude`。
3. **开两个 AI 窗口串行接力**（如 Codex + Antigravity 打开同一目录，**严禁并行改代码**）：
   - **A 定方案**：在 A 窗口粘贴 [`prompts/agent-a.md`](prompts/agent-a.md) 并在末尾写明需求（首次使用可附一句先建档 `MEMORY.md`），等方案确认；
   - **B 写代码**：复制 A 回复末尾的派活指令，在 B 窗口粘贴 [`prompts/agent-b.md`](prompts/agent-b.md) + 派活指令专注实现并自测；
   - **A 独立复查**：复制 B 回复末尾的复查指令回给 A，按下方完整复查流程运行 `git status -uall`（直接阅读未跟踪新文件）、分开核对 `git diff --cached` 与 `git diff`（已有提交再查分支差异）并独立复跑检查，通过后由你确认提交/推送。

> 省 Token 提示：日常实现、复查与返工默认跳过 `MEMORY.md`。需要换新窗口或旧窗说胡话止损时，见下方「[换新窗口接管](#换新窗口接管正常换窗--防说胡话)」。

## 项目背景

不同 AI Agent 各有所长：有的擅长梳理需求、权衡架构与严格审查，有的擅长专注写代码与排查实现细节。但单个 Agent 独自完成整个项目时，很容易陷入思维盲点、跨窗口丢失上下文，或者在未充分验证时误判“已完成”。

本项目源于本地双工具（Codex + Antigravity）与开源仓库 PR 协作的真实实践：通过轻量、标准化的 Markdown 协议把 **「定方案并经用户确认 → 单主题小步实现 → 独立交叉复查」** 固化下来，让多个 Agent 像团队一样相互核查以提高准确性；同时用按需读取的 [`MEMORY.md`](templates/MEMORY.md) 解决“新对话既想快速了解项目全貌、又不想每轮重复读消耗过多 Token”的矛盾。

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

1. **自有项目（协作文档随仓库维护）**：把 [`templates/`](templates/) 下的 [`AGENTS.md`](templates/AGENTS.md)、[`PROJECT.md`](templates/PROJECT.md) 和 [`HANDOFF.md`](templates/HANDOFF.md) 复制到目标项目根目录（已有同名文件时按结构合并，保留原规则）；需要跨对话沉淀项目背景与目录地图时，一并放入可选的 [`MEMORY.md`](templates/MEMORY.md)。
2. **给外部或开源仓库提 PR（协作文档不入库）**：先检查目标仓库是否已跟踪同名文件，再按情况处理：
   - **上游未跟踪** `AGENTS.md` / `PROJECT.md` / `HANDOFF.md`（及可选 `MEMORY.md`）：复制到根目录后写入本地 `.git/info/exclude`（仅对未跟踪文件且仅对本机生效，不改 `.gitignore`）。
   - **上游已跟踪**同名文件（例如上游自带 `AGENTS.md`）：**严禁修改或暂存上游文件**；遵守上游原规范，将个人协作文档命名为根目录 `LOCAL_AGENTS.md`、`LOCAL_PROJECT.md`、`LOCAL_HANDOFF.md`（及可选 `LOCAL_MEMORY.md`）后写入 `.git/info/exclude`（或放到外层工作区目录并在派活指令中写明路径），绝不使用 `git add -f`。**两个角色提示词会先引导按「本轮显式指定规则路径 > 根目录 `LOCAL_AGENTS.md` > 根目录 `AGENTS.md`」读取协作规则，再按规则自动选定文档：决策与交接按「本轮消息显式指定路径 > 根目录 `LOCAL_*.md` > 根目录默认文件」选定；项目记忆按「本轮消息显式指定路径 > 有效交接中上一棒派活指定的路径 > 根目录 `LOCAL_MEMORY.md` > 根目录 `MEMORY.md`」选定（即使新窗口仅说“按交接接着做”，也能沿用上一棒留在有效交接里的外部路径；先遵守上游 `AGENTS.md` 且绝不修改上游已跟踪文件）。**

```powershell
# Windows PowerShell — 示例 A：上游未跟踪根目录协作文档时（前导 / 仅匹配仓库根目录，不影响子目录同名文件）
Add-Content .git/info/exclude "`n/AGENTS.md`n/PROJECT.md`n/HANDOFF.md`n/MEMORY.md"

# Windows PowerShell — 示例 B：上游已跟踪同名文件时（使用根目录 LOCAL_ 前缀避免冲突与污染）
Add-Content .git/info/exclude "`n/LOCAL_AGENTS.md`n/LOCAL_PROJECT.md`n/LOCAL_HANDOFF.md`n/LOCAL_MEMORY.md"
```

```bash
# macOS / Linux / Git Bash — 示例 A：上游未跟踪根目录协作文档时
printf '\n/AGENTS.md\n/PROJECT.md\n/HANDOFF.md\n/MEMORY.md\n' >> .git/info/exclude

# macOS / Linux / Git Bash — 示例 B：上游已跟踪同名文件时
printf '\n/LOCAL_AGENTS.md\n/LOCAL_PROJECT.md\n/LOCAL_HANDOFF.md\n/LOCAL_MEMORY.md\n' >> .git/info/exclude
```

> 两道防线：`git commit` 前必须看 `git status -uall`、`git diff --cached --stat` 并复核 `git diff --cached` 实际内容；`git push` / `gh pr create` 前必须核对 `git diff --stat <base>...HEAD` 与 `git diff <base>...HEAD` 实际内容。

3. 打开 A 或 B 的窗口，粘贴对应的 [`Agent A 提示词`](prompts/agent-a.md) 或 [`Agent B 提示词`](prompts/agent-b.md)，并在末尾附上本轮任务（若文档在外层目录，顺手写明路径）。
4. 跨网页窗口或不同机器接力时，同步工作区/分支，或在聊天中一并提供三份常规 Markdown 文档与相关改动；**若本轮需要读取项目记忆（尤其是放在外层目录或被 `.git/info/exclude` 排除的本地 `MEMORY.md`），须一并同步或直接贴出对应记忆内容**，避免接手方因本地路径不可访问而漏读。

## 四份文件各自管什么

| 文件 | 设计意图与内容 | 更新时机 |
| --- | --- | --- |
| [`AGENTS.md`](templates/AGENTS.md) | 分为**第一部分：多 Agent 协作区**（默认与 `LOCAL_*.md` 发现规则、三层角色优先级、串行接力、4 态独立状态、分查暂存/工作区与对齐 `HEAD` 复跑规则、换窗接管口令、本机避坑）与**第二部分：GitHub 提交与开源协作区**（单主题小步 PR、推送红线、同名文件不污染规则、两道内容自检）。 | 协作规则或本机避坑变动时 |
| [`PROJECT.md`](templates/PROJECT.md) | 当前主题的目标、验收条件、已确认架构（独立记录设计/实现/验证/复查 4 态，写明部分验证缺口）、区分「已复现 / 待复现」的问题清单、运行验证入口。 | 目标或架构决策变动时 |
| [`HANDOFF.md`](templates/HANDOFF.md) | 顶部标明上下棒角色与当前阶段、本轮单主题目标、实测命令与结果、按轮追加的独立复查与返工记录（绑定实际核对对象，新改动立即失效）、首句带角色声明的派活指令。 | 每轮交接、复查、提交或返工时 |
| [`MEMORY.md`](templates/MEMORY.md) | **默认不读，按需选读（省 Token）**：保存完整的项目背景与定位（立项痛点、目标场景、交付形态与非目标）、技术栈与目录地图、全局约束与历史里程碑决策；即使新窗口只要三件套资料已够也跳过，仅在显式要求读取，或首次接手/开新主题且三件套缺全局背景时按需读取。 | 首次建档与里程碑交付时精炼追加 |

## 直接派活示例

- **首次建档或新窗口接手项目**：在 A 窗口粘贴 [`prompts/agent-a.md`](prompts/agent-a.md) 并附上：

> 先读 `MEMORY.md` 了解项目背景、目录地图与历史决策（首次使用则扫描仓库先建档 `MEMORY.md`），再核对设置页和存储模块，梳理“设置导出”的单主题范围、验收条件与接口方案，写入 PROJECT.md 与 HANDOFF.md，等我确认后再给 B 派活。

- **日常接力实现与复查**（跳过 `MEMORY.md` 省 Token）：方案确认后，复制 A 生成的指令（首句已声明“你是本轮的 Agent B”），在 B 的窗口粘贴 [`prompts/agent-b.md`](prompts/agent-b.md) 接着做；B 完成后，复制 B 生成的复查指令回给 A 独立核对。查看完整四轮闭环演示：[设置导出四轮交接与返工示例](examples/settings-export.md)。

## 换新窗口接管（正常换窗 & 防说胡话）

无论前一个窗口正常换新，还是长对话后开始说胡话（**切勿让说胡话的旧窗口写交接总结**），只需一句口令即可冷启动接管，新窗口会先只读自检并汇报对项目的理解，等你确认它真懂了再动手：

- **根目录 `AGENTS.md` 本身含本规则，且工具会自动加载根目录 `AGENTS.md`（如 Codex）**：新窗口可直接发裸口令 `你是新的 A` 或 `你是新的 B`；
- **启用 `LOCAL_AGENTS.md` / 外层规则文件、上游自带 `AGENTS.md` 未含本规则，或使用不自动加载的窗口（如空白 Antigravity）**：**不得仅发裸口令**，请发 `读 LOCAL_AGENTS.md，你是新的 A`（或 `读 AGENTS.md，你是新的 A` / 附规则路径），或粘贴 [`agent-a.md`](prompts/agent-a.md) / [`agent-b.md`](prompts/agent-b.md) 并在末尾写 `你是新的 A` / `你是新的 B`（若规则文件在外层目录，粘贴提示词时也须一并写明规则路径）。

收到口令后，新窗口**只读不改**并输出 3 项核对结果：
1. **项目与当前目标理解**（用自己的话复述范围与关键验收，便于你判断它是否真理解）；
2. **代码现场与交接核对**（将旧 `HANDOFF.md` 视为待核实线索，实查 `git status -uall`、`git diff --cached`、`git diff` 与分支差异）；
3. **下一步或止损建议**（即便工作区干净，只要交接与源码/分支差异矛盾、关键检查失败、存在疑似误提交或你指出旧窗说胡话，同样进入「保留接着修 / 局部回退或修订提交 / 干净重来」3 选 1 止损方案等你拍板——注意普通 `git stash` 不包含未跟踪文件，操作后须用 `git status -uall` 核实；凡进入异常接管，无论选择 3 选 1 中的哪一项（含「保留接着修」），确认后一律先重置 `PROJECT.md` / `HANDOFF.md` 中的旧通过状态、未核实验证状态与旧派活，凡执行了 `git stash`、回退或重置提交等任何 Git 止损操作（不论是否改代码），完成后均须复核最终工作区并恢复可能被覆盖的重置记录与状态；只要止损改动了代码（无论文档是否入 Git），还须按最终代码重新判定实现与验证状态，不得沿用止损前验证结论，未在最终代码上复测即标 `未验证`）。
