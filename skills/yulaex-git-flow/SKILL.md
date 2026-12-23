---
name: yulaex-git-flow
description: Git 分支开发流程：按需求从确认的基线检出 feature/hotfix 集成分支，默认直接在集成分支开发、等用户 check 后再 commit，可选 worktree 并行开发，集成分支与 master/develop/release 的合并和 push 由用户拍板。当用户要求新建需求分支、hotfix、切换或合并分支、使用 worktree 并行开发时触发。Git branch workflow with integration branches, optional worktrees, and user-gated merge and push.
metadata:
  author: yulae
  version: "1.0.0"
---

# 分支与 Worktree 开发流程

## 总原则
- 与具体 agent 工具无关；worktree 集中放置，工具无法指定路径时可用其默认位置，但须回报实际路径，清理同理。
- 一大需求一条集成分支，新需求用 feature、线上修复用 hotfix，同走本流程。集成分支默认 checkout 在主工作区；是否开 worktree 由用户决定，未明确要求不开、直接在集成分支开发，明确要求才建 agent 分支加 worktree。
- <owner> 默认取系统登录用户名（`whoami`），用户指定从其指定；<需求名> 用英文 kebab-case，仅小写字母、数字、连字符。

## 开工前
- 基线无默认值、不许猜：新建集成分支前经用户确认才检出。新需求还是续作以用户的话为准，拿不准就问，不默认新拉分支。
- 自查本工作区：当前分支、未提交改动、未 push 提交。未 push 提交在基线等共享分支上停手问用户，在集成分支/agent 分支属正常、回报 push 状态即可；其他工作区的分支未 push 只回报、不阻断。不 stash、不擅自提交或 push、不丢弃改动。例外：默认模式下本需求待 check 的未提交改动属正常，续作同一需求可继续，但处理完前不在本工作区切分支或合并；来源不明的未提交改动仍停手问用户。

## 建集成分支
- 自查通过且基线已确认后，先 `git fetch` 更新 `origin/<基线>` 再切集成分支，不 checkout 基线再 pull：新需求 `git checkout --no-track -b feature/<owner>/<需求名>-<YYYYMMDD> origin/<基线>`，修复 `git checkout --no-track -b hotfix/<owner>/<修复名>-<YYYYMMDD> origin/<基线>`，主工作区随之切换。
- 必须带 --no-track，否则 git 把 `origin/<基线>` 设为 upstream，裸 `git push` 会直推远程基线。
- 并行第二条集成分支：主工作区已 checkout 一条集成分支、用户要求并行新需求或 hotfix 时，不切主工作区，用 worktree 单独检出：`git worktree add --no-track -b <feature|hotfix>/<owner>/<名>-<YYYYMMDD> <根>/<仓目录名>/<分支扁平名> origin/<基线>`；原分支未 push 或未提交均不受影响。各 agent 只在自己的工作区和分支上工作。
- 续作或合并前先 fetch 对比 `origin/<集成分支>`，远程领先停手问用户、不自动 pull，远程无此分支跳过对比。续作不开新分支，在集成分支所在工作区 `git checkout <集成分支>`；检出后查 upstream（`git branch -vv`），指向基线说明是旧方法建的，先 `git branch --unset-upstream` 再继续。
- 同一分支只能在一个工作区 checkout。

## 开发方式与 Worktree
- worktree 不散放仓目录：根由用户指定，未指定用默认根 `~/projects/work-space/worktrees/` 并在开工计划中明示；路径 `<根>/<仓目录名>/<分支扁平名>/`，扁平名即分支名把 `/` 换成 `-`。
- 默认模式：在集成分支所在工作区直接改；改完停下报改动文件清单与概要，不 commit、不 push，等用户 check 后按指令 commit（按提交规范）或继续改，丢弃改动须有明确指令。中途改开 worktree 时，先问用户未提交改动如何处理，不擅自 stash 或搬运。
- worktree 模式（用户明确要求才开）：基于集成分支最新提交建 agent 分支，名带需求名、日期、需求号，不许只用裸需求号，无需求号默认 0000：`git worktree add --no-track -b agent/<需求名>-<YYYYMMDD>-<需求号> <根>/<仓目录名>/<分支扁平名> <集成分支>`；目标目录已存在停手问用户，不覆盖、不复用不明目录；并行撞同名加序号后缀（如 -2）。提交只落在 agent 分支上；agent 分支纯本地、不 push，备份或跨机协作先问用户。

## 提交规范
- 格式：`类型(范围): 项目名称#事项ID 描述`，描述一句话、不写句号；范围用服务名或功能名，同一需求内一致；无事项 ID 默认 0000，other 本就不关联事项，填 0000。
- 类型只许从固定清单选，不许自创：feat 新功能/需求开发、fix 缺陷修复、perf 性能优化、test 测试相关变更、docs 文档变更、style 不影响语义的格式调整（空格/缩进/分号等）、refactor 重构（不新增功能、不修复缺陷）、build 构建系统变更、other 以上不满足且不需要关联事项。不许用 merge 和 revert，与远端门禁冲突；拿不准用 other 或 fix。
- 示例：`feat(order): example-project#1234 新增订单自动分配`、`docs(api): example-project#0000 补充接口说明`；合并提交类型用 other（修复类合并可用 fix）：`other(order): example-project#1234 合并 agent/order-export-20260101-1234 至集成分支`。

## 合并
- agent 分支合入集成分支，agent 可自行合并：合并前 agent 改动须全部提交、worktree 干净，残留未提交改动停手报清单给用户确认，不擅自提交或丢弃；集成分支比 agent 开工时新了，先把其最新状态反向合入 agent 分支，无冲突且确认无误后再合回。
- 在集成分支所在工作区合并：`git merge --no-ff agent/<需求名>-<YYYYMMDD>-<需求号>`；用户在 IDE 手动合并（如 IDEA 的 Merge into Current）与命令行等价。冲突一律停手，不自行解决，写明冲突文件和内容问用户拍板，等决定后才继续。
- 集成分支与 master/develop/release 等长期分支之间的合并，无论哪个方向，都须经用户拍板或明确指示并指明方向，agent 不主动执行、不猜目标分支。hotfix 合并完成后提醒用户决定是否同步进其他长期分支和在途集成分支，不默认同步。
- 集成分支是否 push 由用户决定，未明确说 push 不许 push，每次合并后回报 push 状态；首次 push 显式 `git push -u origin <集成分支>`（远程无此分支会自动创建，upstream 指到自己分支），upstream 未指到自己分支前不许裸 `git push`。
- 合并成功后先保留 worktree 和 agent 分支，验收后还要改直接在原分支继续（先反向合入集成分支最新状态）；需求确认完成、hotfix 完成或用户提出清理时，才移除 worktree、删 agent 分支，并行集成分支的 worktree 同理。集成分支后续合并完成后提醒用户清理；清理时发现未提交改动或未合并提交停手问用户，不许 `git worktree remove --force` 或 `git branch -D` 强删。
