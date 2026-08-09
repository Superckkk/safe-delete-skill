# safe-delete-skill

该skill源于codex在没备份的情况下误删了我的项目源码。。。

一个跨平台 Agent Skill（Claude Code / opencode 通用）：**把"删除"从高风险操作变成可追溯的安全流程**。

核心机制：agent 永不直接执行删除命令（`rm` / `Remove-Item` 等），需要"删除"文件时一律 `mv` 至项目根目录的 `trash/` 回收文件夹，配合自动 git 提交与任务结束时的回收区审查，让每一次"删除"都可恢复、可审查。

## 三条铁律

1. **永不执行删除**：无论环境是否配置拦截，agent 一律不得自行执行删除命令。需要删除时，将文件移动至项目根目录的 `trash/` 回收文件夹（不存在则先创建）。
2. **每次改动自动提交**：每个逻辑单元完成后立即 git 提交（Conventional Commits 规范），提交前用 `git status --porcelain` 甄别范围，只暂存本次任务相关文件。
3. **结束时审查回收区**：任务收尾前列出 `trash/` 内容清单，把最终清理决策权交还给用户，agent 绝不擅自清空。

## 安装

将 `skill/safe-file-changes/` 目录复制到你的 agent skills 目录：

- **Claude Code**：`~/.claude/skills/safe-file-changes/`
- **opencode**：`~/.config/opencode/skills/safe-file-changes/`
- **Codex**：`~/.agents/skills/safe-file-changes/`

## 推荐配置：硬性拦截删除命令

skill 本身约束 agent 行为；若你的环境支持命令级 permission 规则（如 opencode），建议同时配置硬拦截，双保险：

```jsonc
// ~/.config/opencode/opencode.jsonc
{
  "permission": {
    "bash": {
      "rm *": "deny",
      "Remove-Item*": "deny",
      "del *": "deny",
      "rd *": "deny",
      "rmdir *": "deny",
      "shred *": "deny",
      "git clean*": "deny"
    }
  }
}
```

## 工作流程示例

```
用户: "删除 src/legacy.js 和整个 src/old-module/ 目录"

1. 检查 trash/ 是否存在，不存在则新建
2. mv src/legacy.js trash/legacy.js
   mv src/old-module trash/old-module
3. git add src/legacy.js src/old-module   # 原路径，git 自动记录为删除
   git commit -m "chore: 移除遗留文件"
4. 任务结束: 输出 trash/ 清单，询问用户:
   - 确认清理 → 用户手动执行 Remove-Item -Recurse -Force "trash"（Windows）
     / rm -rf trash（Unix）
   - 要恢复 → agent 用 mv 移回原路径
```

## 平台支持

- **Windows PowerShell**：`mv`/`mkdir` 是 `Move-Item`/`New-Item` 的别名，开箱即用
- **Linux / macOS**：原生 `mv`/`mkdir`，无需改动

## 注意事项

- 若 `.gitignore` 已追加 `trash/` 但文件夹此前已被 git 追踪，需执行 `git rm -r --cached trash` 将其移出索引
- 项目根目录以 `git rev-parse --show-toplevel` 为准，`trash/` 一律建在根目录，不散落子目录

## License

[MIT](LICENSE)
