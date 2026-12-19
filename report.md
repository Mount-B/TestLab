# Lab0 实验报告

- 姓名 / GitHub：Mount-B
- 学号：25300680098
- 个人仓库：https://github.com/Mount-B/TestLab
- 环境：Windows 11 + WSL2（Ubuntu 26.04.1），git 2.53.0

这是我第一次用 Git 完整做一次实验。Git 相关的操作都在 WSL 里完成，Windows 这边只用来看文件和写报告。文中截图都是终端里的实际运行记录。

## 一、文档里的几个问题

### 1. 之前有过多人协同开发的经历吗？用什么方式分工？

没有。以前课程里的小组作业基本是大家各自写一部分，最后把文件传过来拼成一份，没有用过分枝，也没有 code review。所以这次要在两个分支上各改一次 `main.c`、再合并出冲突，是我第一次碰到合并冲突。

动手之前我其实有点怕冲突，以为会很乱。真看到 Git 的输出反而不慌了：它只是把两个分支各改的内容用 `<<<<<<<`、`=======`、`>>>>>>>` 标出来，让开发者自己挑。我们这次两边都只是改了同一行的一句 `printf`，删掉标记、把两句话都留下，再 `git add`、`git commit` 就好了。现在回头看，冲突本身不算什么问题，主要是得清楚两边各自想干什么。

以后要是和同学一起做项目，我打算至少先约定：`main` 保持能跑，每个人从 `main` 拉自己的分支，做完合回去。提交信息也按规范写，方便别人看。

### 2. 为什么设计"暂存-提交"两个步骤？

一开始我也觉得 `git add` 有点多此一举，直接提交不就行了。后来发现自己改东西的时候，工作区里经常同时有好几个不同用途的改动，比如我改了 `main.c`，又顺手存了一个临时文件、或者动了别的文件。有了暂存区，我可以只把这次想提交的文件 `git add` 进去。

另外提交之前还能用 `git diff --cached` 看一眼到底要提交什么，发现不对可以用 `git restore --staged` 撤回。没暂存的改动留在工作区，不会进这一次提交。后面做合并冲突时，`git add` 又变成了"这个冲突我解决了"的标记。所以我觉得暂存区更像是一个缓冲，让人能决定这次提交的粒度，而不是工作区里有什么就一次全提交了。

### 3. `git branch` 和 `git branch -a` 的区别

`git branch` 只列本地分支，当前所在的分支前面会有一个 `*`。

`git branch -a` 除了本地分支，还会把远程跟踪分支也列出来，名字长这样：`remotes/origin/main`。如果仓库里有多个 worktree，它还会标出分支在哪些 worktree 里被检出。

区别在于它们来自不同的引用命名空间：本地分支在 `refs/heads/` 下，远程跟踪分支在 `refs/remotes/` 下。`git branch -a` 显示的是上一次 `git fetch` 时的状态，不是远端的实时情况；别人新推的分支要先 fetch 才能看到。要看远端有哪些分支就用 `-a`（或者 `-r` 只看远程），要切分支就用 `git switch`。

## 二、实验步骤

### 环境

在 WSL 里先确认了版本和身份配置：

```bash
git --version                      # git version 2.53.0
git config --global user.name      # Mount-B
git config --global user.email     # mtb82828690@qq.com
ssh -T git@github.com              # Hi Mount-B! You've successfully authenticated...
```

测试 SSH 的时候在 WSL 里本来就有密钥，所以后面克隆、推送都在 WSL 里做了。

仓库 `Mount-B/TestLab` 是按文档用模板仓库 [ICS-26Fall-FDU/GitLab](https://github.com/ICS-26Fall-FDU/GitLab) 点的 `Use this template` → `Create a new repository` 建的。克隆下来只有一个 `Initial commit`（`819fc15`），里面有 `main.c`、`Makefile`、`README.md` 和 `.github/workflows/classroom.yml`。

### 任务 2：完成 `main.c` 的 TODO

`main.c` 里唯一的 TODO 就是把 `printf` 的字符串换成自己想打印的内容。我改成了：

```c
printf("Hello, ICS 2026 Fall! This is Mount-B's Lab0.\n");
```

然后提交：

```bash
git add main.c
git commit -m "feat(main): print my own sentence to complete the Lab0 TODO"
# [main da12204] feat(main): print my own sentence to complete the Lab0 TODO
```

改的时候注意到一个点：仓库自带的 autograder 判断的是程序输出是否和原来的 `Hello, world!` 不同，所以只改注释、不改字符串是不算的。

![任务 2：克隆仓库、填写 TODO 并提交](assets/fig1-task2-todo-commit.png)

*图 1：克隆后的仓库状态、模板原文、修改后的 `main.c` 和第一次提交。*

### 任务 4：分支与合并冲突

文档要求两个分支的提交在合并时必须冲突。我让 `feature` 和 `main` 都去改 `main.c` 第 6 行的 `printf`，同一个文件同一行，这样合的时候应该会冲突。

```bash
git switch -c feature
# 把第 6 行改成 printf("Hello from the feature branch!\n");
git add main.c && git commit -m "feat(feature): greet from the feature branch"   # 42c4efa

git switch main
# 把第 6 行改成 printf("Hello from the main branch!\n");
git add main.c && git commit -m "feat(main): greet from the main branch"         # f9701b9

git merge feature
```

合并时的输出：

```text
Auto-merging main.c
CONFLICT (content): Merge conflict in main.c
Automatic merge failed; fix conflicts and then commit the result.
```

`git status` 里 `main.c` 显示 `both modified`，打开文件能看到冲突标记：

```c
<<<<<<< HEAD
    printf("Hello from the main branch!\n");
=======
    printf("Hello from the feature branch!\n");
>>>>>>> feature
```

解决的办法就是删掉这三个标记行，留下自己想保留的内容。我把两句话并成了一句：

```c
    printf("Hello from the main branch and the feature branch!\n");
```

然后：

```bash
git add main.c
git status                    # All conflicts fixed but you are still merging.
git commit --no-edit          # [main d091aa9] Merge branch 'feature'
```

合并后的提交图里能看到两条分支汇到了一起：

```text
*   d091aa9 (HEAD -> main) Merge branch 'feature'
|\
| * 42c4efa (feature) feat(feature): greet from the feature branch
* | f9701b9 feat(main): greet from the main branch
|/
* da12204 feat(main): print my own sentence to complete the Lab0 TODO
* 819fc15 Initial commit
```

![任务 4：git merge feature 的冲突现场](assets/fig2-merge-conflict.png)

*图 2：冲突现场，`CONFLICT (content)` 以及文件里的冲突标记。*

![任务 4：解决冲突并完成合并提交](assets/fig3-resolve-conflict.png)

*图 3：解决冲突后的 `main.c`、合并提交 `d091aa9` 和提交树；最后用 grep 确认没有残留的冲突标记。*

### 本地编译验证

推送前在 Windows 侧用 MinGW gcc 编译跑了一下，确认改过的程序能编译、输出也变了：

```text
$ gcc -Wall -O2 -o main.exe main.c
$ ./main.exe
Hello from the main branch and the feature branch!
```

![本地编译与运行校验](assets/fig4-build-verify.png)

*图 4：编译无警告，输出和模板原来不一样。*

### 推送到 GitHub

```bash
git push origin main
# To github.com:Mount-B/TestLab.git
#    819fc15..429e21b  main -> main
```

推送以后仓库里的 GitHub Actions 自己跑了 `Autograding Tests` 工作流，其中 `Hello World Modified` 这一步是 success。这一步的逻辑大概是：编译运行，如果输出和 `Hello, world!` 一样就 FAIL，不一样就 PASS。

![推送结果与自动评分](assets/fig5-push-verify.png)

*图 5：推送后本地和远程一致，以及 Actions 自动评分的结果。*

最后按文档把仓库链接交到了 E-Learning：https://github.com/Mount-B/TestLab

## 三、两篇文章的阅读

### 《Commit message 和 Change log 编写指南》

这篇讲提交信息应该怎么写。作者推荐的格式是：

```
<type>(<scope>): <subject>
// 空一行
<body>
// 空一行
<footer>
```

`type` 有七种：`feat`（新功能）、`fix`（修 bug）、`docs`（文档）、`style`（格式）、`refactor`（重构）、`test`（测试）、`chore`（构建/工具）。`subject` 用动词开头、第一人称现在时、首字母小写、结尾不加句号，尽量不超过 50 个字符；整个 header 不超过 72 个字符。body 要写清楚改动的动机，而不是重复代码里写了什么。footer 用来写 `BREAKING CHANGE:` 或者 `Closes #234` 关 issue；撤销提交用 `revert:` 开头并写 `This reverts commit <hash>.`。

文章还提到几个工具：Commitizen 可以交互式生成提交信息，validate-commit-msg 作为 hook 检查格式，conventional-changelog 可以根据提交自动生成 Change log。

我之前写提交信息都是想到什么写什么，比如 "update"、"fix bug" 这种。读完以后试着按这个格式写了下面的提交（`feat(main): ...`），确实以后自己看 log 也会清楚一些。

### 《语义化版本 2.0.0》

版本号 `X.Y.Z` 分别是主版本号、次版本号、修订号：

- 主版本号 X：API 做了不兼容的修改时加；
- 次版本号 Y：向下兼容地加了新功能时加（弃用某个 API 也算），加的时候修订号归零；
- 修订号 Z：只做了向下兼容的问题修复时加。

`0.y.z` 表示还在开发初期，API 随时会变；`1.0.0` 说明公共 API 定下来了。已经发布过的版本号不能改内容，改了就得发新版本。

版本号还可以带先行版本号（`1.0.0-alpha.1`）和构建信息（`1.0.0+20130313144700`）。比较优先级的时候，主、次、修订号按数值比，先行版本号比正式版低，数字标识符比字母标识符低。

文章里说这个规范是为了解决"依赖地狱"：如果库声明依赖 `>=3.1.0 <4.0.0`，那么 3.x 的小版本升级都可以放心用，因为次版本号表示向下兼容。

### 为什么要学 Git

我自己的想法比较简单：

一是这门课后面所有的 Lab 都要用 Git 提交，现在不熟练的话后面会很麻烦。这是最实际的原因。

二是 Git 给了改代码的底气。文档开头那个把 `vector` 换成 `unordered_map` 又改回来的例子，如果没有版本控制，之前的代码就真的找不回来了；有了提交历史，改坏了可以退回去，也能看当时为什么这么改。

三是以后看开源项目、提 issue/PR，基本都要会 Git。早点在课程里练熟，比工作以后再学要好。

## 四、一些建议

1. 文档很长，第一次做很容易漏掉任务。建议在"实验任务"后面做一个小 checklist，把要交的文件、要做的步骤列清楚。
2. 任务 2 最好明确写一句"要改 `printf` 的字符串"，因为文档只说了完成 TODO，而 autograder 看的是输出。我一开始差点以为改注释也算。
3. 在"制造冲突"那一段，可以加一句提示"两个分支都改同一行"，再提醒 `git merge --abort` 可以放弃这次合并重来，这样同学不会在试错上花太多时间。
4. SSH key 的问题：密钥是在哪个环境里生成的，clone/push 就得在哪个环境里做。本机 Windows 上没配 key，WSL 里之前生成过，所以我全程在 WSL 里操作。这一点如果写进文档会省不少事。
