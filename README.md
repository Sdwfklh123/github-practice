# GitHub 练习仓库

这个仓库用于练习 GitHub 与 `gh` CLI 的完整流程：提交、分支、拉取请求、自动检查、合并。

仓库里的内容是教学示例，不是任何真实项目的业务数据。

## 练习命令

- `gh repo view Sdwfklh123/github-practice` 查看仓库信息
- `git log --oneline` 看提交历史
- `gh pr list --repo Sdwfklh123/github-practice` 看拉取请求
- `gh pr checks <编号> --repo Sdwfklh123/github-practice` 看自动检查
- `gh run list --repo Sdwfklh123/github-practice` 看工作流运行
- `gh issue list --repo Sdwfklh123/github-practice` 看议题

## 文件

- `notes/hello.md`：示例笔记，分支练习会改它
- `.github/workflows/ci.yml`：自动检查工作流
