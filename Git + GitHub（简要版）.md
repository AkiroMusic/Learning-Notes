# Git + GitHub

### **一、核心概念与环境配置**

* **工具定位**：
  * **Git**：本地版本控制软件，记录代码修改历史，支持阶段性存档与状态回滚。
  * **GitHub**：远程代码托管网站，用于云端备份代码与 Git 历史记录、多人协作开发及开源分享。
* **安装与验证**：
  * **安装方式**：通过 AI 编程助手（如 Codex、Claude Code）自动安装；Windows 从 Git 官网（git-scm.com）下载安装包并运行 Git Bash；macOS 终端触发安装 Xcode 命令行开发者工具（Command Line Developer Tools）。
  * **验证命令**：`git --version`（输出版本号即安装成功）。
* **全局身份配置**：
  * **核心逻辑**：每次提交（Commit）均需记录提交者姓名与邮箱，单机全局仅需配置一次，无账号校验机制。
  * **配置命令**：
    * `git config --global user.name "你的名字"`
    * `git config --global user.email "你的邮箱"`

---

### **二、存储架构与存档逻辑**

#### **1. 三大核心区域**
* **工作区（Working Directory / Working Tree）**：项目根目录下的用户可见代码文件，直接供开发者编辑。
* **暂存区（Staging Area / Index）**：位于隐藏目录 `.git` 内部，用于逐个挑选、组装下一次准备提交的改动内容。
* **提交历史（Commit History）**：位于 `.git` 内部，存储打包后的永久版本快照（即 Commit）。

#### **2. 存档推导流程**
* **初始化**：进入项目目录（`cd <路径>`）$\rightarrow$ 执行 `git init` 生成隐藏的 `.git` 文件夹，建立空仓库。
* **两步提交法**：**工作区** $\xrightarrow{\text{git add（暂存/Stage）}}$ **暂存区** $\xrightarrow{\text{git commit（提交）}}$ **提交历史**。
* **文件状态流转**：
  * `Untracked files`（未跟踪）：新建文件，Git 尚未纳管。
  * `Changes not staged for commit`（未暂存）：已跟踪文件在工作区发生修改，尚未执行 `git add`。
  * `Changes to be committed`（已暂存）：修改已进入暂存区，等待打包为 Commit。
  * `nothing to commit, working tree clean`：工作区、暂存区与最新 Commit 完全一致，无待处理改动。

#### **3. 存档与查看命令**
* `git status`：查看工作区与暂存区状态。
* `git diff`：查看工作区未暂存的具体行级代码差异（`-` 表示删除，`+` 表示新增；快捷键：`j`/`k` 上下逐行、`f`/`b` 上下翻页、`q` 退出）。
* `git add <文件名>`：将单个或多个指定文件改动复制到暂存区（`.` 代表当前目录所有改动）。
* `git commit -m "提交说明"`：将暂存区所有内容打包生成新版本（Commit）。
* `git log`：查看当前分支的提交历史（包含唯一哈希编号 Commit ID、作者、时间、提交说明；加 `--oneline` 参数可简化为单行显示；按 `q` 退出）。

---

### **三、版本回滚与文件忽略**

#### **1. 三阶段回滚策略**

| 改动所处阶段                           | 推导逻辑                                                     | 执行命令                                                  |
| :------------------------------------- | :----------------------------------------------------------- | :-------------------------------------------------------- |
| **仅在工作区**（未 `add`）             | 直接丢弃工作区改动，恢复至上次提交状态（**仅对已跟踪文件生效**） | `git restore <文件名>` 或 `git restore .`（当前目录全部） |
| **已进暂存区**（已 `add` 未 `commit`） | 先撤出暂存区（Unstage）退回工作区 $\rightarrow$ 再丢弃工作区改动 | 1. `git restore --staged .`<br>2. `git restore .`<br>（若 add 的是**新文件**，第 2 步无效——它已变为未跟踪文件，需 `git restore --staged --worktree .` 或 `git clean -fd`） |
| **已进提交历史**（已 `commit`）        | **方案 A（删除式）**：移动 `HEAD` 指针丢弃历史提交<br>**方案 B（抵消式）**：新增反向 Commit 抵消旧改动，保留完整历史 | 方案 A：`git reset` 系列<br>方案 B：`git revert HEAD`     |

#### **2. HEAD 指针与 Reset / Revert 深度对比**
* **指针定义**：`HEAD` 指向当前分支最新 Commit；`HEAD~1` 指向倒数第二个 Commit；`HEAD~n` 指向往前第 $n$ 个 Commit。
* **`git reset <模式> HEAD~1` 三种模式**：
  * `--hard`：**工作区 + 暂存区 + 提交历史** 三者全部回滚，已跟踪文件的改动彻底清零（高危操作，执行前需确认 `git status` 无未保存的重要修改）。**注意**：未跟踪文件不受影响，需 `git clean -fd` 清理。
  * `--mixed`（默认模式）：回滚 **暂存区 + 提交历史**，改动保留在 **工作区**（适用于撤回重改）。
  * `--soft`：仅回滚 **提交历史**，改动保留在 **工作区 + 暂存区**（适用于直接重新提交）。
* **`git revert HEAD`**：生成与目标 Commit 增删操作完全相反的新 Commit，自动进入 Vim 编辑器确认提交信息（输入 `:wq` 保存退出），不破坏历史记录。

#### **3. 忽略文件（`.gitignore`）**
* **核心定义**：在项目根目录创建 `.gitignore` 隐藏文件，写入无需纳入版本控制的文件名或目录（如个人笔记、系统生成的 `.DS_Store`）。
* **关键结论**：被忽略文件保留在本地工作区，但不再触发 `git status` 未跟踪提示；`.gitignore` 文件本身需通过 `git add` 和 `git commit` 提交至仓库以共享忽略规则。

---

### **四、分支管理与合并策略**

#### **1. 分支本质与核心操作**
* **本质定义**：分支（Branch）即贴在某个 Commit 上的可移动标签/指针；每次新提交，当前分支标签自动前移。
* **工程规范**：`master`（或 `main`）为主分支，须时刻保持代码稳定可用；新功能开发（`feature/xxx`）或紧急缺陷修复（`hotfix/xxx`）均需拉取独立分支，测试通过后再合并回主分支。
* **分支命令**：
  * `git branch <分支名>`：基于当前 Commit 创建新分支（不自动切换）。
  * `git branch`：列出所有本地分支（`*` 号标识当前所在分支，`+` 号标识在其他 Worktree 中打开的分支）。
  * `git switch <分支名>`：切换至指定分支。
  * `git switch -c <分支名>`（等价旧命令 `git checkout -b <分支名>`）：创建并立即切换至新分支。
  * `git branch -d <分支名>`：删除已合并的无用分支。

#### **2. 分支合并（Merge）与两种底层模式**
* **前置条件**：合并是将目标分支合入当前所在分支，执行前必须先切换回接收方分支（如 `git switch master`），再执行 `git merge <待合并分支名>`。
* **模式推导**：
  * **快进合并（Fast-forward）**：目标分支直接从当前 `master` 最新节点延伸，`master` 在此期间无新提交 $\rightarrow$ Git 直接将 `master` 指针前移至目标分支位置，不产生新 Commit。
  * **三方合并（Merge Commit）**：`master` 与目标分支各自有新提交，历史出现分叉 $\rightarrow$ Git 自动创建一个同时连接双方最新节点的“合并 Commit”，并将 `master` 移至该新节点。

#### **3. 合并冲突（Conflict）处理**
* **触发原因**：两条分叉分支修改了同一文件的同一位置，Git 无法自动裁决保留内容，中断自动合并，并在 `git status` 的 `Unmerged paths` 区段下把该文件标记为 `both modified:`。
* **冲突标记结构**：
  * `<<<<<<< HEAD` 至 `=======`：当前所在分支（如 `master`）的修改内容。
  * `=======` 至 `>>>>>>> <分支名>`：待合并分支的修改内容。
* **解决闭环**：手动编辑文件删除三行特殊标记并调整为最终代码 $\rightarrow$ 执行 `git add <冲突文件>` $\rightarrow$ 执行 `git commit` 完成合并提交（若放弃合并可执行 `git merge --abort`）。

---

### **五、Git 进阶工作流（Rebase / Stash / Worktree）**

#### **1. 变基（Rebase）**
* **核心定义**：`git rebase <目标基底分支名>`（如在功能分支执行 `git rebase master`），重新设置当前分支的“地基”（分叉起点）。
* **推导原理**：将当前分支的每个 Commit 依次复制到目标分支最新节点之后逐个重放（Replay），使分叉历史变为线性历史。
* **核心价值**：在长期开发过程中定期同步主分支最新代码，将合并冲突提前分散解决；若合并前主分支未再前进，合入时可 `Fast-forward` 快进合并（若期间主分支又有新提交，则需再次 rebase 或产生合并 Commit）。
* **冲突处理差异**：手动改完冲突文件并执行 `git add` 后，**不执行** `git commit`，而是执行 `git rebase --continue` 继续重放后续 Commit。

#### **2. 临时储藏（Stash）**
* **问题推导**：当前分支有未写完的半成品代码（处于工作区或暂存区），直接切换分支**在改动与目标分支冲突时会**被 Git 拒绝；同时半成品不宜直接 Commit。
* **解决机制**：`.git` 内置 `stash` 临时储藏区，可将未提交改动（WIP, Work In Progress）抽离保存，使工作区与暂存区恢复干净以自由切分支。
* **核心命令**：
  * `git stash`：将**已跟踪文件**的工作区与暂存区未提交改动存入 Stash（未跟踪文件默认不进 Stash，需 `git stash -u`）。
  * `git stash pop`：将 Stash 中的改动弹出并恢复至当前工作区。
* **适用场景**：单目录开发下临时打断（如紧急切分支修 Bug），处理完立即切回恢复。

#### **3. 多工作树（Worktree）**
* **问题推导**：需要长期并行开发多个分支时，频繁执行 `stash` 和 `stash pop` 效率低下；而直接复制项目文件夹会导致两个 `.git` 仓库完全独立、历史割裂。
* **核心定义**：一个 **Worktree** = **独立的工作区 + 独立的暂存区**。通过 Git Worktree 可在本地开启多个项目目录，各目录拥有各自独立的工作区与暂存区，但**共享同一份提交历史（同一个底层 Git 仓库）**。
* **核心结论**：任一目录提交的 Commit 会立即写入共享仓库；另一 Worktree 通常检出不同分支，默认 `git log` 只显示当前分支，可用 `git log --all`、`git branch -v` 或切到对应分支查看。删除子 Worktree 目录不会丢失已提交的代码历史。
* **操作命令**：
  * `git worktree add -b <新分支名> <新目录路径> <基底分支名>`：基于基底分支创建新分支，并挂载到指定的新目录中。
  * `git worktree list`：查看所有 Worktree 目录及其绑定的分支（若中文路径显示为八进制转义码，可执行 `git config --global core.quotepath false` 关闭转义）。
  * `git worktree remove <目录路径>`：彻底移除指定 Worktree 的物理文件夹及 Git 内部关联记录（禁止直接将文件夹拖入回收站/废纸篓，且执行前终端需先 `cd` 退出该目录）。

---

### **六、GitHub 远程协作与备份**

#### **1. SSH Key 身份验证机制**
* **非对称加密逻辑**：GitHub 已废除账号密码推送验证，改用 SSH 密钥对。本地生成两个文件——**私钥**（留存本地，严禁泄露，用于推送时生成不可伪造的数字签名）与 **公钥**（`.pub` 后缀，上传至 GitHub，用于校验签名合法性）。
* **配置闭环**：
  1. **生成密钥对**：`ssh-keygen -t ed25519 -C "邮箱"`（一路回车使用默认路径 `~/.ssh/id_ed25519` 及空密码）。
  2. **提取公钥**：`cat ~/.ssh/id_ed25519.pub`，复制输出的公钥文本。
  3. **绑定平台**：GitHub 网页端进入 `Settings` $\rightarrow$ `SSH and GPG keys` $\rightarrow$ `New SSH key`，粘贴公钥保存。
  4. **连通测试**：`ssh -T git@github.com`（首次连接输入 `yes` 确认主机指纹）。

#### **2. 远程仓库关联与日常同步**
* **创建远程仓库**：GitHub 创建空仓库（Repository），指定英文仓库名、可见性（Public 公开 / Private 私有），推送已有本地项目时**不勾选**初始化 `README`、`.gitignore` 和 `license`。
* **核心同步命令**：
  * `git remote add origin <远程仓库SSH地址>`：将远程仓库地址记录到本地 Git，并起别名为 `origin`。
  * `git push -u origin master`：将本地 `master` 分支完整代码及全部历史 Commit 推送至远程 `origin` 仓库；`-u` 参数用于建立本地 `master` 与远程 `origin/master` 的追踪绑定关系。
  * `git push`：首次 `-u` 绑定后，后续日常开发的标准三步流为：`git add` $\rightarrow$ `git commit` $\rightarrow$ `git push`。
* **远程状态提示（`git status`）**：
  * `Your branch is ahead of 'origin/master' by N commits`：本地存在 $N$ 个新提交尚未推送到远程。
  * `Your branch is up to date with 'origin/master'`：本地分支与远程分支完全同步。
* **拉取恢复（Clone）**：
  * `git clone <远程仓库SSH地址> [自定义本地文件夹名]`：将远程 GitHub 仓库的完整代码文件与全部历史提交记录完整拉取至本地。