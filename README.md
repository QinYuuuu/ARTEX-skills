# ARTEX-skills

ARTEX 技能集合，初始内容复制自 ARTEX 源码仓库的 `skills/` 目录。

仓库根目录作为 Skill 根目录，每个子目录包含独立的 `SKILL.md` 及其脚本、参考资料：

```text
api-recon/
playwright-cli/
scopesentry/
```

使用时将 ARTEX 的 `ARTEX_SKILL_DIR` 环境变量或 `skill_dir` 配置指向本仓库的检出目录，并在 ARTEX 中配置各 Agent 的技能可见性。

本仓库提供技能文件；ARTEX 自动从 Git 仓库同步的功能尚未接入。
