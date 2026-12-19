# Git and GitHub cheat sheet (English)

A bilingual version is available in [CHEATSHEET.bn.md](CHEATSHEET.bn.md) (Bangla).

## One-time setup
~~~
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
~~~

## Start a project
~~~
git init                         # turn the current folder into a repository
git clone https://github.com/USER/REPO.git   # copy an existing repository
~~~

## Everyday workflow
~~~
git status                       # what changed?
git add file.txt                 # stage one file (git add . stages everything)
git commit -m "Add login page"   # save a snapshot with a message
git log --oneline                # short history
git diff                         # unstaged changes; add --staged for staged ones
~~~

## Branches
~~~
git branch                       # list branches
git switch -c feature/login      # create and move to a new branch
git switch main                  # go back to main
git merge feature/login          # merge the branch into the current one
git branch -d feature/login      # delete a merged branch
~~~

## Working with GitHub
~~~
git remote add origin https://github.com/USER/REPO.git
git push -u origin main          # first push; later just: git push
git pull                         # fetch and merge the latest changes
git fetch                        # download changes without merging
~~~

## Undo and fix mistakes
~~~
git restore file.txt             # discard unstaged changes in a file
git restore --staged file.txt    # unstage a file but keep the changes
git commit --amend -m "Better message"   # fix the last commit (before pushing)
git revert COMMIT_ID             # new commit that undoes an older one (safe for shared branches)
git stash / git stash pop        # put work aside, then bring it back
~~~

## Good habits
- Commit small, related changes with clear messages ("Fix date format", not "update").
- Pull before you push and work on a branch for each feature.
- Add a <code>.gitignore</code> so secrets, <code>.env</code> files, virtual environments and build output are never committed.
- Never commit passwords, API keys or tokens. If you did, rotate them: deleting the file is not enough.

## Publish a site with GitHub Pages
1. Push your <code>index.html</code> to a repository.
2. Repository **Settings > Pages**, choose **Deploy from a branch**, pick <code>main</code> and <code>/ (root)</code>, then Save.
3. After a minute the site is live at <code>https://USER.github.io/REPO/</code>.
