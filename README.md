## 描述 [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/MianMianChan/yulaex-git-flow)
Git 分支开发流程：按需求从确认的基线检出 feature/hotfix 集成分支，默认直接在集成分支开发、等用户 check 后再 commit，可选 worktree 并行开发，集成分支与 master/develop/release 的合并和 push 由用户拍板。当用户要求新建需求分支、hotfix、切换或合并分支、使用 worktree 并行开发时触发。Git branch workflow with integration branches, optional worktrees, and user-gated merge and push.
## 安装
```sh
npx skills add https://github.com/MianMianChan/yulaex-git-flow --skill yulaex-git-flow
```
## 许可证
MITNC-1.0（MIT + NO CLAUDE），见 [LICENSE](LICENSE)。
