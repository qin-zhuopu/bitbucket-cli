# Bitbucket CLI — 支持的 API 接口列表

> 生成日期: 2026-07-15 | 基于 `master` 分支代码分析

## 概览

| 类别 | 数量 |
|------|------|
| **Bitbucket Cloud API** (`/2.0/`) | 63 个 |
| **Bitbucket Data Center/Server API** (`/rest/`) | 60 个 |
| **OAuth 2.0 端点** | 3 个 |
| **Raw API 透传** | 1 个 |
| **合计** | **127 个** |

HTTP 方法分布: GET 68 · POST 30 · PUT 16 · DELETE 16 · ANY 1

---

## 一、Bitbucket Cloud API (`api.bitbucket.org/2.0`)

源码位置: `pkg/bbcloud/`

### 1.1 用户 / 认证

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 1 | GET | `/user` | 获取当前认证用户信息 | `client.go:CurrentUser` |
| 2 | GET | `/user` | 轻量 ping 请求，更新速率限制遥测数据 | `ping.go:Ping` |

### 1.2 仓库 (Repositories)

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 3 | GET | `/repositories/{workspace}?pagelen={n}` | 列出工作空间下的仓库 | `client.go:ListRepositories` |
| 4 | GET | `/repositories/{workspace}/{repo}` | 获取单个仓库详情 | `client.go:GetRepository` |
| 5 | POST | `/repositories/{workspace}/{slug}` | 创建新仓库 | `client.go:CreateRepository` |

### 1.3 Pull Request

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 6 | GET | `/repositories/{ws}/{repo}/pullrequests?pagelen={n}&state={s}&q={q}` | 列出仓库的 PR | `pullrequests.go:ListPullRequests` |
| 7 | GET | `/workspaces/{ws}/pullrequests/{username}?pagelen={n}&state={s}` | 列出用户在工作空间下的 PR | `client.go:ListWorkspacePullRequests` |
| 8 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}` | 获取单个 PR | `pullrequests.go:GetPullRequest` |
| 9 | POST | `/repositories/{ws}/{repo}/pullrequests` | 创建 PR | `pullrequests.go:CreatePullRequest` |
| 10 | PUT | `/repositories/{ws}/{repo}/pullrequests/{id}` | 更新 PR（标题、描述、reviewer、draft） | `pullrequests.go:UpdatePullRequest` |
| 11 | PUT | `/repositories/{ws}/{repo}/pullrequests/{id}` | 重新打开 PR（state=OPEN） | `pullrequests.go:ReopenPullRequest` |
| 12 | POST | `/repositories/{ws}/{repo}/pullrequests/{id}/decline` | 拒绝 PR | `pullrequests.go:DeclinePullRequest` |
| 13 | POST | `/repositories/{ws}/{repo}/pullrequests/{id}/merge` | 合并 PR | `pullrequests.go:MergePullRequest` |
| 14 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}/merge/task-status/{taskId}` | 轮询异步合并任务状态 | `pullrequests.go:pollMergeTask` |
| 15 | POST | `/repositories/{ws}/{repo}/pullrequests/{id}/approve` | 批准 PR | `pullrequests.go:ApprovePullRequest` |
| 16 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}/diff` | 获取 PR 的 unified diff | `pullrequests.go:PullRequestDiff` |
| 17 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}/diffstat` | 获取 PR 逐文件 diff 统计 | `diffstat.go:PullRequestDiffStat` |

### 1.4 PR 评论

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 18 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}/comments?pagelen={n}` | 列出 PR 评论 | `pullrequests.go:ListPullRequestComments` |
| 19 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}/comments/{cid}` | 获取单条 PR 评论 | `pullrequests.go:GetPullRequestComment` |
| 20 | POST | `/repositories/{ws}/{repo}/pullrequests/{id}/comments` | 添加 PR 评论 | `pullrequests.go:CommentPullRequest` |
| 21 | DELETE | `/repositories/{ws}/{repo}/pullrequests/{id}/comments/{cid}` | 删除 PR 评论 | `pullrequests.go:DeletePullRequestComment` |
| 22 | POST | `/repositories/{ws}/{repo}/pullrequests/{id}/comments/{cid}/resolve` | 解决评论线程 | `pullrequests.go:SetPullRequestCommentThreadResolved` |
| 23 | DELETE | `/repositories/{ws}/{repo}/pullrequests/{id}/comments/{cid}/resolve` | 重新打开（取消解决）评论线程 | `pullrequests.go:SetPullRequestCommentThreadResolved` |

### 1.5 PR 任务

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 24 | GET | `/repositories/{ws}/{repo}/pullrequests/{id}/tasks?pagelen={n}` | 列出 PR 任务 | `tasks.go:ListPullRequestTasks` |
| 25 | POST | `/repositories/{ws}/{repo}/pullrequests/{id}/tasks` | 创建 PR 任务 | `tasks.go:CreatePullRequestTask` |
| 26 | PUT | `/repositories/{ws}/{repo}/pullrequests/{id}/tasks/{tid}` | 更新任务状态（resolved/unresolved） | `tasks.go:SetPullRequestTaskState` |

### 1.6 默认 Reviewer

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 27 | GET | `/repositories/{ws}/{repo}/effective-default-reviewers?pagelen=100` | 获取仓库的有效默认 reviewer | `pullrequests.go:GetEffectiveDefaultReviewers` |

### 1.7 Pipelines

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 28 | GET | `/repositories/{ws}/{repo}/pipelines/?pagelen={n}&sort=-created_on` | 列出仓库最近的 pipeline | `client.go:ListPipelines` |
| 29 | POST | `/repositories/{ws}/{repo}/pipelines/` | 触发新的 pipeline 运行 | `client.go:TriggerPipeline` |
| 30 | GET | `/repositories/{ws}/{repo}/pipelines/{uuid}` | 按 UUID 获取 pipeline | `client.go:GetPipeline` |
| 31 | GET | `/repositories/{ws}/{repo}/pipelines/{buildNumber}` | 按构建编号获取 pipeline | `client.go:GetPipelineByBuildNumber` |
| 32 | GET | `/repositories/{ws}/{repo}/pipelines/{uuid}/steps/?pagelen=100` | 列出 pipeline 步骤 | `client.go:ListPipelineSteps` |
| 33 | GET | `/repositories/{ws}/{repo}/pipelines/{uuid}/steps/{stepUuid}/log` | 获取 pipeline 步骤日志 | `client.go:GetPipelineLogs` |

### 1.8 Commit 状态

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 34 | GET | `/repositories/{ws}/{repo}/commit/{sha}/statuses` | 获取 commit 的构建状态 | `client.go:CommitStatuses` |

### 1.9 Pipeline 变量 — 仓库级别

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 35 | GET | `/repositories/{ws}/{repo}/pipelines_config/variables?pagelen={n}` | 列出仓库 pipeline 变量 | `variables.go:ListRepositoryVariables` |
| 36 | POST | `/repositories/{ws}/{repo}/pipelines_config/variables` | 创建仓库 pipeline 变量 | `variables.go:CreateRepositoryVariable` |
| 37 | PUT | `/repositories/{ws}/{repo}/pipelines_config/variables/{uuid}` | 更新仓库 pipeline 变量 | `variables.go:UpdateRepositoryVariable` |
| 38 | DELETE | `/repositories/{ws}/{repo}/pipelines_config/variables/{uuid}` | 删除仓库 pipeline 变量 | `variables.go:DeleteRepositoryVariable` |

### 1.10 Pipeline 变量 — 工作空间级别

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 39 | GET | `/workspaces/{ws}/pipelines-config/variables?pagelen={n}` | 列出工作空间 pipeline 变量 | `variables.go:ListWorkspaceVariables` |
| 40 | POST | `/workspaces/{ws}/pipelines-config/variables` | 创建工作空间 pipeline 变量 | `variables.go:CreateWorkspaceVariable` |
| 41 | PUT | `/workspaces/{ws}/pipelines-config/variables/{uuid}` | 更新工作空间 pipeline 变量 | `variables.go:UpdateWorkspaceVariable` |
| 42 | DELETE | `/workspaces/{ws}/pipelines-config/variables/{uuid}` | 删除工作空间 pipeline 变量 | `variables.go:DeleteWorkspaceVariable` |

### 1.11 部署环境变量

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 43 | GET | `/repositories/{ws}/{repo}/environments?pagelen=100` | 列出部署环境 | `variables.go:ListDeploymentEnvironments` |
| 44 | GET | `/repositories/{ws}/{repo}/deployments_config/environments/{envUuid}/variables?pagelen={n}` | 列出部署环境变量 | `variables.go:ListDeploymentVariables` |
| 45 | POST | `/repositories/{ws}/{repo}/deployments_config/environments/{envUuid}/variables` | 创建部署环境变量 | `variables.go:CreateDeploymentVariable` |
| 46 | PUT | `/repositories/{ws}/{repo}/deployments_config/environments/{envUuid}/variables/{varUuid}` | 更新部署环境变量 | `variables.go:UpdateDeploymentVariable` |
| 47 | DELETE | `/repositories/{ws}/{repo}/deployments_config/environments/{envUuid}/variables/{varUuid}` | 删除部署环境变量 | `variables.go:DeleteDeploymentVariable` |

### 1.12 Webhooks

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 48 | GET | `/repositories/{ws}/{repo}/hooks` | 列出仓库 webhook | `webhooks.go:ListWebhooks` |
| 49 | POST | `/repositories/{ws}/{repo}/hooks` | 创建 webhook | `webhooks.go:CreateWebhook` |
| 50 | DELETE | `/repositories/{ws}/{repo}/hooks/{uuid}` | 删除 webhook | `webhooks.go:DeleteWebhook` |

### 1.13 分支

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 51 | GET | `/repositories/{ws}/{repo}/refs/branches?pagelen={n}&q={filter}` | 列出仓库分支 | `branches.go:ListBranches` |

### 1.14 Commit / Diff

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 52 | GET | `/repositories/{ws}/{repo}/diff/{spec}` | 获取两个 ref 之间的 unified diff | `commits.go:CommitDiff` |

### 1.15 Issues

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 53 | GET | `/repositories/{ws}/{repo}/issues?pagelen={n}&q={bbql}&sort={sort}` | 列出仓库 issues | `issues.go:ListIssues` |
| 54 | GET | `/repositories/{ws}/{repo}/issues/{id}` | 获取单个 issue | `issues.go:GetIssue` |
| 55 | POST | `/repositories/{ws}/{repo}/issues` | 创建 issue | `issues.go:CreateIssue` |
| 56 | PUT | `/repositories/{ws}/{repo}/issues/{id}` | 更新 issue | `issues.go:UpdateIssue` |
| 57 | DELETE | `/repositories/{ws}/{repo}/issues/{id}` | 删除 issue | `issues.go:DeleteIssue` |

### 1.16 Issue 评论

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 58 | GET | `/repositories/{ws}/{repo}/issues/{id}/comments?pagelen={n}` | 列出 issue 评论 | `issues.go:ListIssueComments` |
| 59 | POST | `/repositories/{ws}/{repo}/issues/{id}/comments` | 添加 issue 评论 | `issues.go:CreateIssueComment` |

### 1.17 Issue 附件

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 60 | GET | `/repositories/{ws}/{repo}/issues/{id}/attachments` | 列出 issue 附件 | `attachments.go:ListIssueAttachments` |
| 61 | POST | `/repositories/{ws}/{repo}/issues/{id}/attachments` | 上传附件（multipart/form-data） | `attachments.go:UploadIssueAttachment` |
| 62 | GET | `/repositories/{ws}/{repo}/issues/{id}/attachments/{filename}` | 下载附件 | `attachments.go:DownloadIssueAttachment` |
| 63 | DELETE | `/repositories/{ws}/{repo}/issues/{id}/attachments/{filename}` | 删除附件 | `attachments.go:DeleteIssueAttachment` |

---

## 二、Bitbucket Data Center/Server API (`/rest/`)

源码位置: `pkg/bbdc/`

### 2.1 Ping / 遥测

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 64 | GET | `/rest/api/1.0/application-properties` | 轻量请求，获取速率限制遥测数据 | `ping.go:Ping` |

### 2.2 用户

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 65 | GET | `/rest/api/1.0/users/{slug}` | 获取用户信息 | `client.go:CurrentUser` |
| 66 | GET | `/rest/api/1.0/users?limit=1` | 验证 Bearer token 凭证 | `auth/auth.go` |

### 2.3 项目

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 67 | GET | `/rest/api/1.0/projects?limit={n}&start={n}` | 列出所有项目 | `projects.go:ListProjects` |

### 2.4 仓库

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 68 | GET | `/rest/api/1.0/projects/{key}/repos?limit={n}&start={n}` | 列出项目下的仓库 | `client.go:ListRepositories` |
| 69 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}` | 获取仓库详情 | `client.go:GetRepository` |
| 70 | POST | `/rest/api/1.0/projects/{key}/repos` | 创建新仓库 | `repos.go:CreateRepository` |

### 2.5 Pull Request

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 71 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests?limit={n}&state={s}&start={n}` | 列出仓库的 PR | `client.go:ListPullRequests` |
| 72 | GET | `/rest/api/1.0/dashboard/pull-requests?limit={n}&state={s}&role={r}&start={n}` | 列出当前用户在所有仓库的 PR | `client.go:ListDashboardPullRequests` |
| 73 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}` | 获取单个 PR | `client.go:GetPullRequest` |
| 74 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests` | 创建 PR | `pullrequests.go:CreatePullRequest` |
| 75 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}` | 更新 PR | `pullrequests.go:UpdatePullRequest` |
| 76 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/decline` | 拒绝 PR | `pullrequests.go:DeclinePullRequest` |
| 77 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/reopen` | 重新打开 PR | `pullrequests.go:ReopenPullRequest` |
| 78 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/merge` | 合并 PR | `pullrequests.go:MergePullRequest` |
| 79 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/approve` | 批准 PR | `pullrequests.go:ApprovePullRequest` |
| 80 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/diff` | 获取 PR 的 unified diff | `pullrequests.go:PullRequestDiff` |
| 81 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/changes?withCounts=true&limit=1000&start={n}` | 获取 PR diff 统计 | `diffstat.go:PullRequestDiffStat` |

### 2.6 PR 评论

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 82 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/activities?limit={n}&start={n}` | 列出 PR 评论（通过 activities） | `pullrequests.go:ListPullRequestComments` |
| 83 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments` | 添加 PR 评论 | `pullrequests.go:CommentPullRequest` |
| 84 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}` | 更新评论（解决/取消解决线程） | `pullrequests.go:SetPullRequestCommentThreadResolved` |
| 85 | DELETE | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}?version={v}` | 删除 PR 评论 | `pullrequests.go:DeletePullRequestComment` |

### 2.7 PR 任务（Blocker Comments）

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 86 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/blocker-comments?limit={n}&start={n}` | 列出 PR 任务 | `tasks.go:ListPullRequestTasks` |
| 87 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/blocker-comments` | 创建 PR 任务 | `tasks.go:CreatePullRequestTask` |
| 88 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/blocker-comments/{cid}` | 获取单个任务 | `tasks.go:getBlockerComment` |
| 89 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/blocker-comments/{cid}` | 更新任务状态 | `tasks.go:SetPullRequestTaskState` |

### 2.8 自动合并

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 90 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/auto-merge` | 获取 PR 自动合并设置 | `automerge.go:GetAutoMerge` |
| 91 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/auto-merge` | 启用自动合并 | `automerge.go:EnableAutoMerge` |
| 92 | DELETE | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/auto-merge` | 禁用自动合并 | `automerge.go:DisableAutoMerge` |

### 2.9 评论 Reactions

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 93 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}/reactions` | 列出评论 reactions | `reactions.go:ListCommentReactions` |
| 94 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}/reactions` | 添加 reaction | `reactions.go:AddCommentReaction` |
| 95 | DELETE | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}/reactions/{emoji}` | 移除 reaction | `reactions.go:RemoveCommentReaction` |

### 2.10 代码建议 (Code Suggestions)

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 96 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}/suggestions/{sid}` | 预览代码建议 | `suggestions.go:SuggestionPreview` |
| 97 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/pull-requests/{id}/comments/{cid}/suggestions/{sid}/apply` | 应用代码建议 | `suggestions.go:ApplySuggestion` |

### 2.11 分支

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 98 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/branches?limit={n}&filterText={f}&start={n}` | 列出仓库分支 | `branches.go:ListBranches` |
| 99 | POST | `/rest/branch-utils/1.0/projects/{key}/repos/{slug}/branches` | 创建分支 | `branches.go:CreateBranch` |
| 100 | DELETE | `/rest/branch-utils/1.0/projects/{key}/repos/{slug}/branches` | 删除分支 | `branches.go:DeleteBranch` |
| 101 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/settings/default-branch` | 设置默认分支 | `branches.go:SetDefaultBranch` |

### 2.12 分支限制（权限）

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 102 | GET | `/rest/branch-permissions/2.0/projects/{key}/repos/{slug}/restrictions` | 列出分支限制 | `branchpermissions.go:ListBranchRestrictions` |
| 103 | POST | `/rest/branch-permissions/2.0/projects/{key}/repos/{slug}/restrictions` | 创建分支限制 | `branchpermissions.go:CreateBranchRestriction` |
| 104 | DELETE | `/rest/branch-permissions/2.0/projects/{key}/repos/{slug}/restrictions/{id}` | 删除分支限制 | `branchpermissions.go:DeleteBranchRestriction` |

### 2.13 用户权限

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 105 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/permissions/users?limit={n}&start={n}` | 列出仓库用户权限 | `permissions.go:ListRepoPermissions` |
| 106 | GET | `/rest/api/1.0/projects/{key}/permissions/users?limit={n}&start={n}` | 列出项目用户权限 | `permissions.go:ListProjectPermissions` |
| 107 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/permissions/users?name={user}&permission={perm}` | 授予仓库权限 | `permissions.go:GrantRepoPermission` |
| 108 | PUT | `/rest/api/1.0/projects/{key}/permissions/users?name={user}&permission={perm}` | 授予项目权限 | `permissions.go:GrantProjectPermission` |
| 109 | DELETE | `/rest/api/1.0/projects/{key}/repos/{slug}/permissions/users?name={user}` | 撤销仓库权限 | `permissions.go:RevokeRepoPermission` |
| 110 | DELETE | `/rest/api/1.0/projects/{key}/permissions/users?name={user}` | 撤销项目权限 | `permissions.go:RevokeProjectPermission` |

### 2.14 默认 Reviewer

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 111 | GET | `/rest/default-reviewers/1.0/projects/{key}/repos/{slug}/reviewers?sourceRepoId={id}&targetRepoId={id}&sourceRefId={ref}&targetRefId={ref}` | 获取分支对的默认 reviewer | `reviewers.go:GetDefaultReviewers` |
| 112 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/default-reviewers/groups` | 列出 reviewer 组 | `reviewers.go:ListReviewerGroups` |
| 113 | PUT | `/rest/api/1.0/projects/{key}/repos/{slug}/default-reviewers/groups?name={group}` | 添加 reviewer 组 | `reviewers.go:AddReviewerGroup` |
| 114 | DELETE | `/rest/api/1.0/projects/{key}/repos/{slug}/default-reviewers/groups?name={group}` | 移除 reviewer 组 | `reviewers.go:RemoveReviewerGroup` |

### 2.15 Commit 状态

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 115 | GET | `/rest/build-status/1.0/commits/{sha}` | 获取 commit 的构建状态 | `client.go:CommitStatuses` |

### 2.16 Commit / Diff

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 116 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/compare/diff?from={from}&to={to}` | 获取两个 ref 之间的 unified diff | `commits.go:CommitDiff` |

### 2.17 Webhooks

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 117 | GET | `/rest/api/1.0/projects/{key}/repos/{slug}/webhooks` | 列出仓库 webhook | `webhooks.go:ListWebhooks` |
| 118 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/webhooks` | 创建 webhook | `webhooks.go:CreateWebhook` |
| 119 | DELETE | `/rest/api/1.0/projects/{key}/repos/{slug}/webhooks/{id}` | 删除 webhook | `webhooks.go:DeleteWebhook` |
| 120 | POST | `/rest/api/1.0/projects/{key}/repos/{slug}/webhooks/{id}/test` | 触发测试 webhook 投递 | `webhooks.go:TestWebhook` |

### 2.18 管理

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 121 | GET | `/rest/api/1.0/admin/logs/settings` | 获取日志配置 | `admin.go:GetLoggingConfig` |
| 122 | PUT | `/rest/api/1.0/admin/logs/settings` | 更新日志配置 | `admin.go:UpdateLoggingConfig` |
| 123 | POST | `/rest/secrets-manager/1.0/keys/rotate` | 轮换加密密钥 | `admin.go:RotateSecret` |

---

## 三、OAuth 2.0 认证端点

源码位置: `pkg/oauth/`

| # | 方法 | URL | 功能 | 源码 |
|---|------|-----|------|------|
| 124 | GET | `https://bitbucket.org/site/oauth2/authorize` | OAuth2 授权 URL（浏览器中打开） | `cloud.go` / `flow.go:buildAuthorizeURL` |
| 125 | POST | `https://bitbucket.org/site/oauth2/access_token` | OAuth2 token 交换（code→token、refresh） | `cloud.go` / `flow.go:exchangeCode,RefreshToken` |
| 126 | GET | `https://api.bitbucket.org/2.0/user` | 验证 OAuth token 获取用户信息 | `flow.go:fetchUsername` |

---

## 四、Raw API 透传

| # | 方法 | 路径 | 功能 | 源码 |
|---|------|------|------|------|
| 127 | ANY | 任意路径 | `bkt api <path>` — 向已配置的 Bitbucket 主机发送任意 HTTP 请求 | `pkg/cmd/api/api.go:runAPI` |

---

## 五、CLI 命令 → API 映射

| CLI 命令 | 调用的 API |
|----------|-----------|
| `bkt auth login` | Cloud: #1, #124, #125, #126 · DC: #65 或 #66 |
| `bkt auth status` | 无 API（仅读配置/密钥存储） |
| `bkt auth logout` | 无 API（仅删配置/密钥存储） |
| `bkt auth doctor` | 无 API（读配置，检查 macOS Keychain） |
| `bkt api <path>` | #127（任意转发） |
| `bkt pr list` | Cloud: #6, #1, #7 · DC: #71, #72 |
| `bkt pr view` | Cloud: #8 · DC: #73 |
| `bkt pr create` | Cloud: #9, #27 · DC: #74, #111 |
| `bkt pr edit` | Cloud: #10, #8, #27 · DC: #75, #73, #111 |
| `bkt pr checkout` | Cloud: #8 · DC: #73 |
| `bkt pr diff` | Cloud: #17, #16 · DC: #81, #80 |
| `bkt pr approve` | Cloud: #15 · DC: #79 |
| `bkt pr merge` | Cloud: #13, #14 · DC: #78 |
| `bkt pr decline` | Cloud: #12 · DC: #76, #100 |
| `bkt pr reopen` | Cloud: #11 · DC: #77 |
| `bkt pr publish` | Cloud: #10 · DC: #75 |
| `bkt pr comment` | Cloud: #20 · DC: #83 |
| `bkt pr comments` (list) | Cloud: #18 · DC: #82 |
| `bkt pr comments` (delete) | Cloud: #21 · DC: #85 |
| `bkt pr comments` (resolve) | Cloud: #22 · DC: #84 |
| `bkt pr comments` (unresolve) | Cloud: #23 · DC: #84 |
| `bkt pr tasks` (list) | Cloud: #24 · DC: #86 |
| `bkt pr tasks` (create) | Cloud: #25 · DC: #87 |
| `bkt pr tasks` (resolve) | Cloud: #26 · DC: #89 |
| `bkt pr reactions` (list) | DC: #93 — **仅 DC** |
| `bkt pr reactions` (add) | DC: #94 — **仅 DC** |
| `bkt pr reactions` (remove) | DC: #95 — **仅 DC** |
| `bkt pr suggestions` (show) | DC: #96 — **仅 DC** |
| `bkt pr suggestions` (apply) | DC: #97 — **仅 DC** |
| `bkt pr auto-merge` (status) | DC: #90 — **仅 DC** |
| `bkt pr auto-merge` (enable) | DC: #91 — **仅 DC** |
| `bkt pr auto-merge` (disable) | DC: #92 — **仅 DC** |
| `bkt pr reviewer-group` (list) | DC: #112 — **仅 DC** |
| `bkt pr reviewer-group` (add) | DC: #113 — **仅 DC** |
| `bkt pr reviewer-group` (remove) | DC: #114 — **仅 DC** |
| `bkt pr checks` | Cloud: #34 · DC: #115 |
| `bkt repo list` | Cloud: #3 · DC: #68 |
| `bkt repo view` | Cloud: #4 · DC: #69 |
| `bkt repo create` | Cloud: #5 · DC: #70 |
| `bkt repo default-reviewers` | Cloud: #27 · DC: #111 |
| `bkt branch list` | Cloud: #51 · DC: #98 |
| `bkt branch create` | DC: #99 — **仅 DC** |
| `bkt branch delete` | DC: #100 — **仅 DC** |
| `bkt branch rebase` | 无 API（纯 git 操作） |
| `bkt branch protect` | DC: #102, #103, #104 — **仅 DC** |
| `bkt commit diff` | Cloud: #52 · DC: #116 |
| `bkt issue list` | Cloud: #53 — **仅 Cloud** |
| `bkt issue view` | Cloud: #54 — **仅 Cloud** |
| `bkt issue create` | Cloud: #55 — **仅 Cloud** |
| `bkt issue edit` | Cloud: #56 — **仅 Cloud** |
| `bkt issue delete` | Cloud: #57 — **仅 Cloud** |
| `bkt issue attachment` (list) | Cloud: #60 — **仅 Cloud** |
| `bkt issue attachment` (upload) | Cloud: #61 — **仅 Cloud** |
| `bkt issue attachment` (download) | Cloud: #62 — **仅 Cloud** |
| `bkt issue attachment` (delete) | Cloud: #63 — **仅 Cloud** |
| `bkt pipeline list` | Cloud: #28 — **仅 Cloud** |
| `bkt pipeline trigger` | Cloud: #29 — **仅 Cloud** |
| `bkt pipeline view` | Cloud: #30, #31 — **仅 Cloud** |
| `bkt pipeline logs` | Cloud: #32, #33 — **仅 Cloud** |
| `bkt status commit` | DC: #115 — **仅 DC** |
| `bkt status pr` | DC: #73, #115 — **仅 DC** |
| `bkt status pipeline` | Cloud: #30, #32 — **仅 Cloud** |
| `bkt status rate-limit` | Cloud: #2 · DC: #64 |
| `bkt variable list` (repo) | Cloud: #35 — **仅 Cloud** |
| `bkt variable list` (workspace) | Cloud: #39 — **仅 Cloud** |
| `bkt variable list` (deployment) | Cloud: #43, #44 — **仅 Cloud** |
| `bkt variable create` (repo) | Cloud: #36 — **仅 Cloud** |
| `bkt variable create` (workspace) | Cloud: #40 — **仅 Cloud** |
| `bkt variable create` (deployment) | Cloud: #45 — **仅 Cloud** |
| `bkt variable edit` (repo) | Cloud: #37 — **仅 Cloud** |
| `bkt variable edit` (workspace) | Cloud: #41 — **仅 Cloud** |
| `bkt variable edit` (deployment) | Cloud: #46 — **仅 Cloud** |
| `bkt variable delete` (repo) | Cloud: #38 — **仅 Cloud** |
| `bkt variable delete` (workspace) | Cloud: #42 — **仅 Cloud** |
| `bkt variable delete` (deployment) | Cloud: #47 — **仅 Cloud** |
| `bkt webhook list` | Cloud: #48 · DC: #117 |
| `bkt webhook create` | Cloud: #49 · DC: #118 |
| `bkt webhook delete` | Cloud: #50 · DC: #119 |
| `bkt webhook test` | DC: #120 — **仅 DC** |
| `bkt admin rotate-secret` | DC: #123 — **仅 DC** |
| `bkt admin logging` (get) | DC: #121 — **仅 DC** |
| `bkt admin logging` (update) | DC: #122 — **仅 DC** |
| `bkt perms list` (repo) | DC: #105 — **仅 DC** |
| `bkt perms list` (project) | DC: #106 — **仅 DC** |
| `bkt perms grant` (repo) | DC: #107 — **仅 DC** |
| `bkt perms grant` (project) | DC: #108 — **仅 DC** |
| `bkt perms revoke` (repo) | DC: #109 — **仅 DC** |
| `bkt perms revoke` (project) | DC: #110 — **仅 DC** |
| `bkt project list` | DC: #67 — **仅 DC** |

---

## 六、功能模块分类

| 功能领域 | Cloud | DC/Server | 合计 |
|----------|:-----:|:---------:|:----:|
| 用户/认证 | 2 | 2 | 4 |
| 仓库 | 3 | 3 | 6 |
| Pull Request | 12 | 11 | 23 |
| PR 评论 | 6 | 4 | 10 |
| PR 任务 | 3 | 4 | 7 |
| 默认 Reviewer | 1 | 4 | 5 |
| 分支 | 1 | 4 | 5 |
| Commit/Diff | 1 | 1 | 2 |
| Commit 状态 | 1 | 1 | 2 |
| Pipelines | 6 | 0 | 6 |
| Pipeline 变量 | 13 | 0 | 13 |
| Webhooks | 3 | 4 | 7 |
| Issues | 5 | 0 | 5 |
| Issue 评论 | 2 | 0 | 2 |
| Issue 附件 | 4 | 0 | 4 |
| 项目 | 0 | 1 | 1 |
| 用户权限 | 0 | 6 | 6 |
| 分支限制 | 0 | 3 | 3 |
| 自动合并 | 0 | 3 | 3 |
| Reactions | 0 | 3 | 3 |
| 代码建议 | 0 | 2 | 2 |
| 管理 | 0 | 3 | 3 |
| OAuth | 3 | 0 | 3 |
| Raw 透传 | 1 | 0 | 1 |

---

## 七、仅 Cloud 支持的功能

- Issues（创建/查看/编辑/删除/评论/附件）
- Pipelines（列表/触发/查看/日志）
- Pipeline 变量（仓库/工作空间/部署环境级别）
- OAuth 2.0 浏览器认证

## 八、仅 Data Center/Server 支持的功能

- 项目列表
- 用户权限管理（授予/撤销/列出）
- 分支创建/删除/设置默认分支/保护
- 分支限制（branch permissions）
- 自动合并（auto-merge）
- 评论 Reactions
- 代码建议（Code Suggestions）
- Reviewer 组管理
- Webhook 测试
- 管理功能（日志配置、密钥轮换）
- 状态命令（commit/pr/pipeline）

---

> 源码文件: `pkg/bbcloud/` (Cloud) · `pkg/bbdc/` (DC) · `pkg/oauth/` (OAuth) · `pkg/cmd/api/` (Raw API)