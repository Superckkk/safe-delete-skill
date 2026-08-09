---
name: safe-file-changes
description: "Use for ANY task that creates, modifies, moves, or removes files: coding, refactoring, cleanup, deletion, file organization, git commits. Enforces three rules: (1) every change batch is auto-committed to git with a conventional message; (2) nothing is ever deleted — content slated for deletion is moved to the project trash/ folder (created on first use); (3) at task end the agent lists trash contents and asks the user to confirm any real deletion. Not for pure question-answering or read-only tasks."
---

# Safe File Changes

在任何涉及文件变更的任务中，agent 必须遵守以下三条铁律：**自动 git 提交**、**删除一律改为移动至 trash**、**结束时审查回收区**。

## 铁律 1：永不执行删除，改为移动至 trash

**无论环境是否拦截，agent 一律不得自行执行删除命令**（`rm` / `Remove-Item` / `del` / `rd` / `rmdir` / `shred` / `git clean`）。在配置了拦截的环境（推荐配置见 README）中这些命令会被 deny 而直接失败；在未拦截的环境中也同样禁止——删除一律走下方 trash 流程。

**项目根目录的定义**：若项目是 git 仓库，项目根目录一律以 `git rev-parse --show-toplevel` 的输出为准；不是 git 仓库则以任务开始时的当前工作目录为准。所有 `trash` 路径与 `git` 操作都基于该根目录执行，不得散落在子目录中。

需要"删除"任何文件或目录时，一律移动至项目根目录的 `trash/` 回收文件夹（命令按当前操作系统二选一；Windows PowerShell 下 `mv`/`mkdir` 分别是 `Move-Item`/`New-Item` 的别名，同样可用）：

1. **trash 不存在则先新建**：
   - Windows PowerShell：`New-Item -ItemType Directory -Force -Path "<根目录>\trash"`
   - Unix/macOS：`mkdir -p "<根目录>/trash"`
2. 用 `mv` 移动；若 `trash/` 内已有同名内容，追加后缀（如 `old-module-1`），绝不覆盖：

   ```bash
   mv "<根目录>/src/old-module" "<根目录>/trash/old-module"
   ```

3. 若项目是 git 仓库，确保 `.gitignore` 包含 `trash/`，没有则追加，避免回收内容被提交进 git；若 `trash` 在此前已被 git 追踪，追加后执行 `git rm -r --cached trash` 将其移出索引（保留本地文件）。

## 铁律 2：每次改动后自动提交

1. **任务开始**：执行 `git rev-parse --is-inside-work-tree` 检查是否为 git 仓库。不是则 `git init` 并明确告知用户"已自动初始化 git 仓库"。
2. **每组改动完成**（一个逻辑单元，如"完成登录页""重构完工具函数"）后立即提交。提交前先甄别改动范围：

   1. 执行 `git status --porcelain` 查看所有未提交改动
   2. 只暂存**本次任务相关的文件**（按路径 `git add <路径>`），不要把用户自己未提交的无关改动卷进本次提交
   3. 移动进 trash 的文件只需 `git add` 原路径（git 会自然记录为删除），不要暂存 `trash/` 下的内容

   ```bash
   git add <本次任务涉及的文件路径>
   git commit -m "<type>: <简短描述>"
   ```

   - type 用 conventional commits：`feat` / `fix` / `refactor` / `docs` / `style` / `chore` / `test` / `perf`
   - 描述用中文、简洁、说明这一组改动的意图
   - 原路径的"删除"通过 `mv` 发生后提交，历史永远可回滚
3. **不 push**，除非用户明确要求。
4. 若提交被拦截（如用户权限规则 ask），先向用户说明提交内容再执行。

## 铁律 3：任务结束时审查回收区

任务收尾前：

1. 检查 `trash\` 是否存在且有内容。
2. 有内容 → 向用户输出清单，逐条列出本次移动进 trash 的内容（原路径、移动原因）。
3. 询问用户是否确认删除：
   - **用户确认** → agent 仍不得执行删除，改为给出手动命令让用户自己执行：
     - Windows PowerShell：`Remove-Item -Recurse -Force "trash"`
     - Unix/macOS：`rm -rf trash`

   - **用户要恢复** → 用 `mv` 把内容移回原路径。
   - **用户暂不处理** → 保持 `trash` 原样即可，不要清理。

## 例外与边界

- 用户明确要求撤销某次操作时，优先用 git 回滚（`git revert` / `git restore`），回滚本身也走自动提交。
- `git reset --hard` 会覆盖未提交改动，仅当用户明确要求时使用，使用前先确认。
- 不要把 `trash` 的清理混入"铁律 1"的移动逻辑——清理永远是用户手动执行的最后一步。
