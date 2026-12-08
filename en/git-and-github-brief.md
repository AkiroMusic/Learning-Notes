# Git + GitHub (Quick Reference)

### **I. Core Concepts and Environment Setup**

* **Tool roles**:
  * **Git**: Local version control software that records the history of code changes and supports staged snapshots and state rollback.
  * **GitHub**: A remote code hosting website used for cloud backup of code and Git history, collaborative development, and open-source sharing.
* **Installation and verification**:
  * **Installation methods**: Install automatically through an AI coding assistant (e.g. Codex, Claude Code); on Windows, download the installer from the Git website (git-scm.com) and run Git Bash; on macOS, trigger the installation of the Xcode Command Line Developer Tools from Terminal.
  * **Verification command**: `git --version` (if the version number is printed, the installation succeeded).
* **Global identity configuration**:
  * **Core logic**: Every commit must record the committer's name and email; this only needs to be configured once globally per machine, and there is no account verification mechanism.
  * **Configuration commands**:
    * `git config --global user.name "Your Name"`
    * `git config --global user.email "your email"`

---

### **II. Storage Architecture and Snapshot Logic**

#### **1. The Three Core Areas**
* **Working Directory / Working Tree**: The user-visible code files under the project root, edited directly by the developer.
* **Staging Area / Index**: Located inside the hidden `.git` directory; used to pick and assemble, one by one, the changes that will go into the next commit.
* **Commit History**: Located inside `.git`; stores packaged permanent version snapshots (i.e. commits).

#### **2. Snapshot Flow**
* **Initialization**: Enter the project directory (`cd <path>`) $\rightarrow$ run `git init` to generate a hidden `.git` folder and create an empty repository.
* **Two-step commit flow**: **working tree** $\xrightarrow{\text{git add (stage)}}$ **staging area** $\xrightarrow{\text{git commit}}$ **commit history**.
* **File state transitions**:
  * `Untracked files` (untracked): Newly created files that Git is not yet tracking.
  * `Changes not staged for commit` (not staged): A tracked file has been modified in the working tree, and `git add` has not been run yet.
  * `Changes to be committed` (staged): The changes are in the staging area, waiting to be packaged into a commit.
  * `nothing to commit, working tree clean`: The working tree, staging area, and latest commit are completely identical, with no pending changes.

#### **3. Snapshot and Inspection Commands**
* `git status`: View the state of the working tree and staging area.
* `git diff`: View the specific line-level code differences not yet staged in the working tree (`-` indicates a deletion, `+` indicates an addition; shortcuts: `j`/`k` move up/down line by line, `f`/`b` page up/down, `q` quit).
* `git add <filename>`: Copy the changes of one or more specified files into the staging area (`.` represents all changes in the current directory).
* `git commit -m "commit message"`: Package everything in the staging area into a new version (commit).
* `git log`: View the commit history of the current branch (including the unique hash Commit ID, author, time, and commit message; add the `--oneline` option to condense it to a single line; press `q` to quit).

---

### **III. Version Rollback and Ignoring Files**

#### **1. Three-Stage Rollback Strategy**

| Stage of the change                    | Reasoning                                                    | Command                                                   |
| :------------------------------------- | :----------------------------------------------------------- | :-------------------------------------------------------- |
| **Working tree only** (not `add`ed)    | Discard the working tree changes directly and restore to the last commit state (**tracked files only**) | `git restore <filename>` or `git restore .` (all in the current directory) |
| **Already in the staging area** (`add`ed but not `commit`ted) | First unstage back to the working tree (Unstage) $\rightarrow$ then discard the working tree changes | 1. `git restore --staged .`<br>2. `git restore .`<br>(if the `add`ed file was **new**, step 2 does nothing — it is now untracked; use `git restore --staged --worktree .` or `git clean -fd` instead) |
| **Already in commit history** (`commit`ted) | **Option A (deletion-based)**: Move the `HEAD` pointer to discard the historical commits<br>**Option B (offsetting)**: Create a new reverse commit to offset the old changes, preserving the full history | Option A: the `git reset` family<br>Option B: `git revert HEAD` |

#### **2. HEAD Pointer and In-Depth Reset / Revert Comparison**
* **Pointer definition**: `HEAD` points to the latest commit of the current branch; `HEAD~1` points to the second-to-last commit; `HEAD~n` points to the commit $n$ steps back.
* **The three modes of `git reset <mode> HEAD~1`**:
  * `--hard`: Rolls back all three at once — **working tree + staging area + commit history** — and completely wipes changes to **tracked files** (a high-risk operation; before running it, confirm with `git status` that there are no unsaved important modifications). **Note**: untracked files are unaffected; clean them with `git clean -fd`.
  * `--mixed` (default mode): Rolls back the **staging area + commit history**, leaving the changes in the **working tree** (suitable for undoing and re-editing).
  * `--soft`: Rolls back the **commit history** only, leaving the changes in the **working tree + staging area** (suitable for committing again directly).
* **`git revert HEAD`**: Creates a new commit whose additions and deletions are exactly the opposite of the target commit, and automatically opens the Vim editor to confirm the commit message (type `:wq` to save and exit); the history is not destroyed.

#### **3. Ignoring Files (`.gitignore`)**
* **Core definition**: Create a hidden `.gitignore` file in the project root and write into it the file names or directories that should not be under version control (e.g. personal notes, the system-generated `.DS_Store`).
* **Key conclusion**: Ignored files remain in the local working tree but no longer trigger untracked-file prompts in `git status`; the `.gitignore` file itself must be committed to the repository via `git add` and `git commit` so that the ignore rules are shared.

---

### **IV. Branch Management and Merge Strategies**

#### **1. The Nature of Branches and Core Operations**
* **Definition**: A branch (Branch) is a movable label/pointer attached to a commit; with every new commit, the current branch label moves forward automatically.
* **Engineering conventions**: `master` (or `main`) is the main branch and must always keep the code stable and usable; both new feature development (`feature/xxx`) and urgent bug fixes (`hotfix/xxx`) require creating an independent branch, which is merged back into the main branch after tests pass.
* **Branch commands**:
  * `git branch <branch-name>`: Create a new branch based on the current commit (does not switch automatically).
  * `git branch`: List all local branches (the `*` marks the current branch; `+` marks a branch opened in another worktree).
  * `git switch <branch-name>`: Switch to the specified branch.
  * `git switch -c <branch-name>` (equivalent to the old command `git checkout -b <branch-name>`): Create and immediately switch to a new branch.
  * `git branch -d <branch-name>`: Delete a useless branch that has already been merged.

#### **2. Branch Merging and Its Two Underlying Modes**
* **Prerequisite**: A merge integrates the target branch into the branch you are currently on; before running it, you must switch back to the receiving branch (e.g. `git switch master`), then run `git merge <branch-to-merge>`.
* **Mode derivation**:
  * **Fast-forward merge**: The target branch extends directly from the current latest node of `master`, and `master` has no new commits in the meantime $\rightarrow$ Git simply moves the `master` pointer forward to the target branch's position, producing no new commit.
  * **Three-way merge (Merge Commit)**: Both `master` and the target branch have new commits, so the history diverges $\rightarrow$ Git automatically creates a "merge commit" that connects the latest nodes of both sides, and moves `master` to this new node.

#### **3. Handling Merge Conflicts**
* **Trigger cause**: Two diverged branches modify the same location in the same file, and Git cannot automatically decide which content to keep, so it interrupts the automatic merge and marks the file as `both modified:` under the `Unmerged paths` section of `git status`.
* **Conflict marker structure**:
  * `<<<<<<< HEAD` up to `=======`: The modifications from the branch you are currently on (e.g. `master`).
  * `=======` up to `>>>>>>> <branch-name>`: The modifications from the branch to be merged.
* **Resolution loop**: Manually edit the file to delete the three special marker lines and settle on the final code $\rightarrow$ run `git add <conflicted-file>` $\rightarrow$ run `git commit` to complete the merge commit (if you give up the merge, run `git merge --abort`).

---

### **V. Advanced Git Workflows (Rebase / Stash / Worktree)**

#### **1. Rebase**
* **Core definition**: `git rebase <target-base-branch>` (e.g. run `git rebase master` on a feature branch) resets the "foundation" (fork point) of the current branch.
* **Derivation principle**: Each commit on the current branch is copied in turn on top of the target branch's latest node and replayed one by one, turning a diverged history into a linear history.
* **Core value**: During long-term development, periodically sync the latest code from the main branch, spreading merge conflicts out to be resolved earlier; if the main branch has not advanced in the meantime, the final merge can be a clean `Fast-forward` (if it has advanced, you need to rebase again or accept a merge commit).
* **Difference in conflict handling**: After manually fixing the conflicted files and running `git add`, **do not** run `git commit`; instead run `git rebase --continue` to continue replaying the subsequent commits.

#### **2. Temporary Stash**
* **Problem derivation**: The current branch has unfinished, half-done code (in the working tree or staging area); switching branches directly **is refused by Git when the changes conflict with the target branch**; at the same time, half-done work is not suitable for a direct commit.
* **Solution**: `.git` has a built-in temporary holding area called `stash` that can lift the uncommitted changes (WIP, Work In Progress) out and save them, restoring the working tree and staging area to a clean state so you can switch branches freely.
* **Core commands**:
  * `git stash`: Save the uncommitted changes to **tracked files** in the working tree and staging area into the stash (untracked files are not included by default; use `git stash -u`).
  * `git stash pop`: Pop the changes from the stash and restore them to the current working tree.
* **Applicable scenarios**: Temporary interruptions under single-directory development (e.g. urgently switching branches to fix a bug); switch back and restore as soon as the task is done.

#### **3. Multiple Worktrees**
* **Problem derivation**: When multiple branches need to be developed in parallel over the long term, running `stash` and `stash pop` frequently is inefficient; directly copying the project folder, however, results in two completely independent `.git` repositories with split histories.
* **Core definition**: A **Worktree** = **an independent working tree + an independent staging area**. With Git Worktree, you can open multiple project directories locally; each directory has its own independent working tree and staging area, but **shares the same commit history (the same underlying Git repository)**.
* **Key conclusion**: A commit made in any directory is immediately written to the shared repository; the other Worktree usually has a different branch checked out, so the default `git log` only shows the current branch — use `git log --all`, `git branch -v`, or switch to the relevant branch to see it. Deleting a child Worktree directory does not lose the committed code history.
* **Commands**:
  * `git worktree add -b <new-branch-name> <new-directory-path> <base-branch-name>`: Create a new branch based on the base branch and mount it in the specified new directory.
  * `git worktree list`: View all Worktree directories and the branches they are bound to (if Chinese paths are displayed as octal escape codes, run `git config --global core.quotepath false` to turn off escaping).
  * `git worktree remove <directory-path>`: Completely remove the physical folder of the specified Worktree and Git's internal association record (never drag the folder directly into the Recycle Bin/Trash, and `cd` out of that directory in the terminal before running it).

---

### **VI. GitHub Remote Collaboration and Backup**

#### **1. SSH Key Authentication Mechanism**
* **Asymmetric encryption logic**: GitHub has abolished account-password push authentication and switched to SSH key pairs. Two files are generated locally — the **private key** (kept locally, never leaked; used to generate an unforgeable digital signature when pushing) and the **public key** (`.pub` suffix, uploaded to GitHub, used to verify the legitimacy of the signature).
* **Configuration loop**:
  1. **Generate a key pair**: `ssh-keygen -t ed25519 -C "email"` (press Enter all the way to use the default path `~/.ssh/id_ed25519` and an empty passphrase).
  2. **Extract the public key**: `cat ~/.ssh/id_ed25519.pub`, then copy the output public key text.
  3. **Bind the platform**: On the GitHub website, go to `Settings` $\rightarrow$ `SSH and GPG keys` $\rightarrow$ `New SSH key`, paste the public key and save.
  4. **Connectivity test**: `ssh -T git@github.com` (on the first connection, enter `yes` to confirm the host fingerprint).

#### **2. Remote Repository Association and Daily Sync**
* **Create a remote repository**: Create an empty repository on GitHub, specifying an English repository name and visibility (Public / Private); when pushing an existing local project, **do not check** the initialization of `README`, `.gitignore`, and `license`.
* **Core sync commands**:
  * `git remote add origin <remote-repo-SSH-URL>`: Record the remote repository URL in local Git and give it the alias `origin`.
  * `git push -u origin master`: Push the complete code and all historical commits of the local `master` branch to the remote `origin` repository; the `-u` option establishes the tracking relationship between local `master` and remote `origin/master`.
  * `git push`: After the initial `-u` binding, the standard three-step workflow for daily development is: `git add` $\rightarrow$ `git commit` $\rightarrow$ `git push`.
* **Remote status messages (`git status`)**:
  * `Your branch is ahead of 'origin/master' by N commits`: There are $N$ new local commits that have not yet been pushed to the remote.
  * `Your branch is up to date with 'origin/master'`: The local branch is fully in sync with the remote branch.
* **Pull and restore (Clone)**:
  * `git clone <remote-repo-SSH-URL> [custom-local-folder-name]`: Pull the complete code files and all historical commit records of the remote GitHub repository down to the local machine.
