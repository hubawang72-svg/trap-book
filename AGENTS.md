# AGENTS.md

本文件是所有 AI agent 在这个仓库里工作的统一规则，开始任何工作前先读完。
ZCode、MiniMax Code 等会自动读取本文件；如果你的工具没有读取它，用户会要求你先读。

## 1. 项目是什么

- 微信小程序，原生开发（WXML / WXSS / JS）。不是 MiniMax Mini App 插件，不是 H5，不是网页。
- 小程序源码在 `miniprogram/`，只有这个目录会被上传到微信。仓库根目录只放工具和协作文档。
- 下面的 ES5 规范只约束 `miniprogram/` 下的 JS。

## 2. 代码规范（硬性）

- JS 一律写 ES5：用 `var` 声明，函数写成 `function name() {}` 或 `name: function () {}`。
  不用 let、const、箭头函数、class、模板字符串、解构、展开运算符、默认参数、async / await、生成器、for...of。
- 页面用 `Page({})`，自定义组件用 `Component({})`，入口用 `App({})`。
- JSON 不写注释，不带多余的逗号。
- 小程序代码不引入任何第三方组件库、npm 包、UI 框架、构建步骤。确有需要，先开 issue 征得用户同意。
- 缩进 4 空格；字符串用单引号；语句结尾带分号。
- 命名：文件和目录用 kebab-case（`order-list`）；变量和函数用 camelCase；WXML 的 class 用 kebab-case。
- 界面文案克制：不写 AI 提示类文案和剧透式说明，不用表情符号。
- 注释说明"为什么这样做"，不要复述代码。

## 3. 目录约定

路径都相对 `miniprogram/`：

| 路径 | 放什么 |
|---|---|
| `app.js` `app.json` `app.wxss` `sitemap.json` | 全局入口和全局配置 |
| `pages/<name>/<name>.js` `.wxml` `.wxss` `.json` | 页面。一个目录一个页面，目录名和文件名相同 |
| `components/<name>/` | 自定义组件 |
| `utils/` | 工具函数，不依赖界面 |
| `data/` | 静态数据 |
| `images/` | 图片，单张尽量小于 100KB |
| `config/` | 接口地址、常量 |

页面只放在 `pages/` 下，组件只放在 `components/` 下。检查脚本按这个约定核对 `app.json` 的页面注册。

## 4. 分工与边界

- 一个任务 = 一个 Issue，一个 PR = 一个任务。领到任务先用 `gh issue view <编号>` 读完整需求。
  没有 issue 的任务，先请用户建一个，或者征得同意后代建。
- 按页面或组件切分任务。一个 PR 只做一个页面（或一个组件）的一件事，不要在一个 PR 里做多个页面。
- 公共文件指：`app.json`、`app.js`、`app.wxss`、`config/`、`utils/` 里已有的文件、`project.config.json`、`scripts/`、`githooks/`、`.github/`、`AGENTS.md`。
  对公共文件只允许下面这些最小改动，并且单独成一个 commit：
  - `app.json`：在 `pages` 数组末尾追加自己的页面。
  - `app.js`：在 `globalData` 里追加字段，不改已有字段。
  - `app.wxss`：在文件末尾追加新的样式类，不改已有样式。
  - 其余情况（改 tabBar、改 window、改已有工具函数的行为、加全局样式等）一律先开 issue 征求用户同意。
- 不改任务范围以外的文件。不做顺手的重构、重命名、格式化，不批量改引号或缩进。

## 5. Git 工作流

### 工位

每个 agent 只在自己的工位里工作，不共用文件夹。

- `D:\code\miniapp`：主工作区，始终停在 `main`。只用微信开发者工具打开它预览和上传，agent 不在这里改代码。
- `D:\code\miniapp-zcode`：ZCode 的工位。
- `D:\code\miniapp-minimax`：MiniMax Code 的工位。
- 其他电脑：各自的 clone 就是工位。新 clone 的仓库先执行一次 `git config core.hooksPath githooks`，让第 6 节说的钩子生效。本文件里的流程用到了 GitHub CLI（`gh`），需要先安装它并执行 `gh auth login` 登录自己的 GitHub 账号。
- 本机这几个文件夹里，git 访问 GitHub 走的是本机代理（`127.0.0.1:7897`）。推送或拉取失败时多半是代理软件没开，告诉用户，不要自行改代理配置。

### 开工

在自己的工位里执行，从最新的 `main` 切出任务分支：

```bash
git fetch --prune origin                 # --prune 顺带清掉远端已删除分支的本地记录，下面的清理靠它判断
git status --short                        # 必须没有输出。有残留改动先问用户，不要带进新任务

git switch --detach origin/main           # 先离开上一个任务的分支，否则它被占用着，下一步清不掉

# 清掉旧分支：远端已经删除、本地还留着、也没有被任何文件夹占用
git for-each-ref --format='%(refname:short) %(upstream:track) %(worktreepath)' refs/heads | awk '$2 == "[gone]" && $3 == "" {print $1}' | while read -r branch; do git branch -D "$branch"; done

git switch --no-track -c feat/12-home-banner origin/main
```

- `git fetch` 必须带 `--prune`。清理靠"远端已经删除"来认出旧分支；不带的话，远端已删除的分支在本地看起来仍然存在，清理会什么都不做，也不报错。
- 中间那步 `git switch --detach origin/main` 只是临时落脚，让上一个任务的分支不再被占用，紧接着就会被清理掉。如果 `git branch --show-current` 没有输出，说明停在游离状态，是最后一步切分支没有成功，重新执行那一步。
- 如果 git 提示 `leaving N commits behind`，说明有提交落在了游离状态上。先按它给出的命令把这个提交保存成分支（`git branch <名字> <提交号>`），再问用户怎么处理，不要忽略这条提示。
- 分支名：`<类型>/<issue编号>-<简短英文>`，类型用 feat、fix 或 chore。如果 `git switch -c` 提示分支已经存在，在名字末尾加 `-2`。
- `--no-track` 让新分支一开始不跟踪任何分支，第一次 `git push -u` 之后才跟踪它自己的远端分支。
- 一律从 `origin/main` 切新分支，不需要先切到 `main`。本机的工位里 `main` 被主工作区占用，切过去会报错。

### 收工

```bash
node scripts/check.js                     # 必须全部通过
git status --short                        # 核对：只应该出现本任务的文件
git add <文件...>                          # 逐个列出文件。不要用 git add -A、git add .、git commit -a
git commit -m "feat(home): 首页轮播图"
git fetch origin
git rebase origin/main                    # 冲突时：解决冲突 → git add → git rebase --continue
node scripts/check.js                     # rebase 之后重新检查
git push -u origin feat/12-home-banner
gh pr create --base main --title "feat(home): 首页轮播图" --body-file <PR 正文文件>
```

- commit 和 PR 的标题格式：`<类型>(<范围>): <中文描述>`。标题里不写编号：合并后 GitHub 会自动在提交标题末尾加上 PR 编号，对应的 Issue 靠正文第一行的 `Closes #<issue编号>` 关联。
- PR 正文写到系统临时目录的文件里，按 `.github/pull_request_template.md` 的结构写，第一行是 `Closes #<issue编号>`。
- 提完 PR 就停下，把 PR 链接报告给用户，由用户审阅合并。
- 本机没装 Node 时跳过本地检查，提 PR 后等 GitHub 上的 "check" 变成绿色。

### PR 开了之后要改

审阅意见要求修改时，在同一个任务分支上追加提交。分支推送过之后不要再 rebase，改用 merge 把 `main` 的新改动并进来，这样普通的 `git push` 就能推上去，不需要改写历史：

```bash
git switch feat/12-home-banner             # 如果当前不在任务分支上
# ……按审阅意见修改……
node scripts/check.js
git add <文件...>
git commit -m "fix(home): 按审阅意见调整轮播图间距"
git fetch origin
git merge origin/main                      # 有冲突时：解决冲突 → git add → git commit
node scripts/check.js
git push
```

改完用 `gh pr comment <PR编号> --body-file <说明文件>` 在 PR 里说明改了什么，然后继续等用户审阅。

### 冲突

- 冲突自己解决：在 `main` 已有改动的基础上放好本任务的改动，不要整文件地取"我的"或"他们的"。
- 解决后重跑 `node scripts/check.js`，并在 PR 里说明解决过冲突、涉及哪些文件。
- 冲突涉及公共文件、且看不清对方的意图时，停下来问用户。

### 审评 PR（用户要求时）

```bash
gh pr view <编号> --json title,body,files
gh pr diff <编号>
```

- 按本文件逐条检查：有没有越界改文件、公共文件的改动是否合规、是否符合代码规范、逻辑是否正确、PR 描述与实际改动是否一致。
- 只有确实需要运行才把 PR 的代码取下来。先确认工位是干净的，再用 `pull/<编号>/head` 取 PR 的最新提交，这样不受本地有没有同名分支的影响：

```bash
git fetch origin +pull/<编号>/head:refs/heads/review/<编号>
git switch review/<编号>
# ……运行、验证……
git switch -                              # 审完回到原来的分支
git branch -D review/<编号>
```
- 结论用 `gh pr review <编号> --comment --body-file <审评文件>` 发到 PR 上，每条问题都带文件名和行号。

## 6. 禁区

- 不直接向 `main` push，不 force push，不改写历史，不合并自己的 PR。
- 仓库自带两个 git 钩子（`githooks/`）：在 `main` 上提交、向 `main` 推送都会被拒绝。这是 `main` 唯一的强制保护。不要修改钩子，也不要绕过：不使用 `--no-verify`，不改写 `core.hooksPath`，不用 `gh api` 之类的接口绕过本机的 git 去改 `main`。
- 不改 `project.config.json` 里的 `appid` 和 `setting`，不改 `scripts/vendor/`。其中 `es6`（"ES6 转 ES5"）是故意关着的：代码本身就是 ES5，开着会掩盖不合规的写法。
- 改了 `scripts/check.js` 之后必须运行 `node scripts/test.js`，全部通过才能提交。
- 不提交：`project.private.config.json`、密钥和令牌、`node_modules/`、临时文件、日志。
- 新增超过 200KB 的文件之前先问用户。
- 不绕过 CI。
- 不上传代码到微信。上传、提审由用户来做。
- 临时文件一律放系统临时目录，用完删除。仓库里不留任何临时文件。
- 需求不清楚、要改公共文件、要加依赖、发现别人的代码有问题：停下来告诉用户或开 issue，不要自行发挥。

## 7. 提 PR 前的自检

1. `node scripts/check.js` 全部通过。它对每个文件只报第一处问题，改完要重新跑，直到通过。
2. `git fetch origin` 之后，`git diff origin/main --stat` 里只有本任务的文件。
3. 逐条对照 Issue 的验收标准。
4. 能在微信开发者工具里验证的都验证过；验证不了的，在 PR 正文里写明。
