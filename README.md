# Git and GitHub Practical Assignment

## Objective
To understand and demonstrate the complete Git and GitHub version control workflow by cloning a remote repository, inspecting and modifying project files locally, staging and committing changes, and pushing the updated repository back to GitHub.

## Description
This repository demonstrates end-to-end versionhkuguyfufufufufgkufujfui control operations using Git and GitHub. Starting from a remote repository hosted on GitHub, the project is cloned to a local machine, updated across all three core files (`README.md`, `about.txt`, and `index.html`), verified with `git status` and `git diff`, committed to the local branch, and pushed back to the `origin` remote.

## Files in this Repository
1. `README.md` — Project overview, workflow documentation, and Git command reference.
2. `about.txt` — Project metadata, student details, tools used, and practical purpose.
3. `index.html` — Clean, responsive webpage presenting the assignment objective, workflow, and commands.

## Git and GitHub Workflow
1. **Environment Check**: Verify Git installation (`git --version`) and remote authentication.
2. **Clone**: Download the remote GitHub repository to the local machine (`git clone`).
3. **Inspect**: Check the current branch (`git branch`) and remote configuration (`git remote -v`).
4. **Modify**: Edit project files locally and review changes (`git status`, `git diff`).
5. **Stage**: Prepare modified files for the next commit (`git add`).
6. **Commit**: Record a snapshot of the staged changes in local Git history (`git commit`).
7. **Push**: Upload local commits to the remote GitHub repository (`git push`).

## Git Commands Used
- `git --version` — Verify that Git is installed and check its version.
- `git clone <url>` — Clone a remote repository to the local machine.
- `git branch` — Check the current local branch.
- `git remote -v` — Display configured remote repository URLs.
- `git status` — Check the working tree and staging area status.
- `git diff` — Inspect line-by-line unstaged modifications.
- `git add <files>` — Stage modified files for commit.
- `git commit -m "<message>"` — Save staged changes to the local repository history.
- `git push origin main` — Push local commits on `main` to GitHub.
- `git log -1 --oneline` — Verify the latest commit in the repository history.

## Conclusion
This practical demonstrates how Git and GitHub work together to track file revisions, maintain a clean commit history, and synchronize local development work with a remote repository for reliable version control and collaboration.
