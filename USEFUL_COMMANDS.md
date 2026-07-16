# Useful Commands Cheatsheet

Commands for Python/conda environments, Jupyter, general project dev, and Git/GitHub — with brief explanations. Built while setting up this repo, expand as you learn more.

---

## 1. Conda Environments

| Command | What it does |
|---|---|
| `conda create -n <name> python=3.11 -y` | Create a new isolated environment with a specific Python version |
| `conda activate <name>` | Switch into an environment (prompt shows `(name)`) |
| `conda deactivate` | Leave the current environment, back to `base` |
| `conda env list` | List all environments and their paths |
| `conda info --envs` | Same as above, alternate command |
| `conda remove -n <name> --all -y` | Delete an environment entirely |
| `conda install <package> -y` | Install a package into the active environment |
| `conda list` | List all packages installed in the active environment |
| `conda list --revisions` | Show install/change history for the env (lets you roll back) |
| `conda update <package>` | Update a package to the latest compatible version |
| `conda env export > environment.yml` | Snapshot the active env (packages + versions) to a file |
| `conda env create -f environment.yml` | Recreate an env from that snapshot file |

---

## 2. pip & requirements.txt

| Command | What it does |
|---|---|
| `pip install <package>` | Install a package into whatever env is currently active |
| `pip install -r requirements.txt` | Install everything listed in the file |
| `pip freeze > requirements.txt` | Dump exact installed versions of everything into the file (reproducible snapshot) |
| `pip list` | Show installed packages in the active env |
| `pip show <package>` | Show details (version, location, dependencies) of one package |
| `pip uninstall <package>` | Remove a package |
| `pip install --upgrade <package>` | Upgrade a single package |

**Note:** `requirements.txt` (hand-written, loose names) is good for *starting* a project. `pip freeze` output (exact pins like `numpy==2.4.6`) is good for *reproducing* an exact env later — they serve different purposes.

---

## 3. Jupyter / Notebooks

| Command | What it does |
|---|---|
| `jupyter lab` | Launch the modern browser-based notebook interface |
| `jupyter notebook` | Launch the classic browser-based interface |
| `python -m ipykernel install --user --name <env> --display-name "<Label>"` | Register the active env as a selectable kernel in Jupyter/VS Code |
| `jupyter kernelspec list` | List all registered kernels and where they live |
| `jupyter kernelspec uninstall <name>` | Remove a registered kernel |
| `Shift+Enter` (in a notebook cell) | Run the current cell, move to next |
| `Ctrl+Enter` (in a notebook cell) | Run the current cell, stay on it |

---

## 4. General Python Project Dev

| Command | What it does |
|---|---|
| `python --version` | Check active Python version |
| `python -m venv .venv` | Create a lightweight virtual env (pip-only alternative to conda) |
| `.\.venv\Scripts\Activate.ps1` | Activate a venv on Windows PowerShell |
| `python script.py` | Run a Python script |
| `python -m pytest` | Run tests (if using pytest) |
| `python -m pip install --upgrade pip` | Upgrade pip itself |
| `where python` (PowerShell) | Show which python.exe is currently first on PATH |

---

## 5. Git — Local Basics

| Command | What it does |
|---|---|
| `git init` | Turn the current folder into a git repository |
| `git status` | Show what's changed / staged / untracked |
| `git add <file>` | Stage a specific file for commit |
| `git add .` | Stage all changed files in current dir (careful — review with `status` first) |
| `git commit -m "message"` | Save staged changes as a new commit |
| `git log --oneline` | Compact commit history |
| `git diff` | Show unstaged changes line-by-line |
| `git diff --staged` | Show staged changes line-by-line |
| `git branch` | List local branches |
| `git branch <name>` | Create a new branch |
| `git checkout <branch>` / `git switch <branch>` | Switch to another branch |
| `git checkout -b <name>` | Create and switch to a new branch in one step |
| `git stash` | Temporarily shelve uncommitted changes |
| `git stash pop` | Reapply stashed changes |
| `git restore <file>` | Discard uncommitted changes to a file |
| `git reset --soft HEAD~1` | Undo the last commit, keep changes staged |

---

## 6. Git — Remote / GitHub

| Command | What it does |
|---|---|
| `git clone <url>` | Copy a remote repo to your machine |
| `git remote -v` | Show configured remotes (e.g. origin) |
| `git remote add origin <url>` | Link a local repo to a GitHub repo |
| `git push origin <branch>` | Upload local commits to GitHub |
| `git push -u origin <branch>` | Push and set the branch to track the remote (only needed first time) |
| `git pull` | Fetch + merge remote changes into your current branch |
| `git fetch` | Download remote changes without merging (safer, lets you inspect first) |
| `git merge <branch>` | Merge another branch into the current one |
| `git rebase <branch>` | Replay your commits on top of another branch (cleaner history, rewrites commits) |

---

## 7. GitHub CLI (`gh`)

| Command | What it does |
|---|---|
| `gh auth login` | Authenticate the CLI with your GitHub account |
| `gh repo create <name>` | Create a new GitHub repo |
| `gh repo clone <owner>/<repo>` | Clone a repo by name instead of URL |
| `gh pr create` | Open a pull request from the current branch |
| `gh pr list` | List open pull requests |
| `gh pr view <number>` | View details of a specific PR |
| `gh issue create` | Open a new issue |
| `gh issue list` | List open issues |

---

## 8. DSA-Specific Habits

| Practice | Why |
|---|---|
| One file/notebook per topic (e.g. `arrays.ipynb`, `graphs.ipynb`) | Keeps related problems and notes together, easy to review before interviews |
| Time yourself and note complexity (Big-O) in a comment above each solution | Builds the habit of analyzing complexity, not just getting the answer |
| Keep a `notes.md` per topic with patterns (e.g. "two pointer", "sliding window") | Pattern recognition is the actual skill being trained, not memorizing solutions |
| Re-solve old problems after a few weeks without looking | Tests retention, not recognition |
