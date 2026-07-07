# LS Agent → Codex 适配包

> 适配自: hanser-05-V/Ls_Claude_Agents v2.0
> 适配日期: 2026-07-07
> 适用: Codex Desktop (Windows)

## 快速安装

`powershell
# 1. 克隆仓库
git clone https://github.com/hanser-05-V/LS_Agent_ToCodex.git

# 2. 复制到 Codex skill 目录
Copy-Item -Path ".\LS_Agent_ToCodex\ls-team" -Destination "C:\Users\Administrator\.codex\skills\ls-team" -Recurse -Force
Copy-Item -Path ".\LS_Agent_ToCodex\skill-tree.md" -Destination "C:\Users\Administrator\.codex\skills\skill-tree\SKILL.md" -Force
`

## 文件说明

| 文件 | 用途 |
|------|------|
| SKILL.md | LS 总管: 多角色协作调度系统 |
| oles/architect.md | 架构导师: 导师/规划/面试3模式 + 第一性原理 |
| oles/bug-detective.md | Bug侦探: 4步排查, 只定位不修复 |
| oles/code-craftsman.md | 编码工匠: 只输出代码, 第一性原理驱动 |
| oles/quality-inspector.md | 品质检查官: 7维审查(含对抗性安全) + 炼金术 |
| oles/document-scribe.md | 文档书记: 记忆库守卫 + 自纠错系统 |
| oles/assistant.md | 小爱助理: 杂务/进度/compaction监控 |
| memory/memory-store.md | 记忆库: 19条规则 + 5抗体 + 7催化剂 |
| skill-tree.md | 全局技能树: Domain→Sub-Domain查找规则 |

## 使用方式

- @LS / Ls / /Ls: 激活全团队协作
- @架构导师 @Bug侦探 @编码工匠 @检查官 @书记 @小爱: 单角色调用

## 核心特性

- 主窗口扮演模式(Codex原生, 零上下文丢失)
- 第一性原理驱动开发 + 对抗性原理审计
- Claude子Agent规则标注为[Claude专属·参考]
- 失败炼金术(抗体+疫苗+催化剂)完整保留
