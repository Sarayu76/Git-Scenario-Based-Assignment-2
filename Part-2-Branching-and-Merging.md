\# Part 2 – Branching and Merging



\## Q11 – Building a Feature Without Touching main



```bash

git switch -c feature/search

git branch --show-current

git branch

```



\*\*Explanation:\*\* Creates a new branch named feature/search and switches to it. The other commands confirm the current branch and list all local branches.



\## Q12 – Renaming and Cleaning Up Branches



```bash

git branch -m featur/login feature/login

git branch -d feature/signup

git push origin --delete feature/signup

```



\*\*Explanation:\*\* Renames the misspelled branch, safely deletes the merged local branch, and deletes the remote branch.



\## Q13 – Merging a Finished Feature in a Straight Line



```bash

git switch main

git merge --ff-only feature/search

git log --oneline --graph

```



\*\*Explanation:\*\* Switches to main and merges feature/search using fast-forward only. No additional merge commit is created.



\## Q14 – Merging Parallel Work with a Merge Commit



```bash

git switch main

git merge --no-ff -m "Merge feature/reports into main" feature/reports

git log --oneline --graph --decorate

```



\*\*Explanation:\*\* Merges feature/reports into main and forces Git to create a separate merge commit.



\## Q15 – Resolving a Merge Conflict in the Website Title



\*\*Commands to start the merge and list conflicted files:\*\*



```bash

git merge feature/footer

git diff --name-only --diff-filter=U

```



\*\*Final content in index.html:\*\*



```html

<title>TechSoft Student Portal</title>

```



\*\*Commands to complete the merge:\*\*



```bash

git add index.html

git commit

```



\*\*Explanation:\*\* Removes the conflict markers, keeps the agreed title, stages the resolved file, and completes the merge.



\## Q16 – Cancelling a Risky Merge



```bash

git diff --name-only --diff-filter=U

git merge --abort

git status

```



\*\*Explanation:\*\* Lists the conflicted files, cancels the ongoing merge, and checks that the working directory is clean.



\## Q17 – Rebasing a Feature onto the Latest main



```bash

git switch feature/profile

git rebase main

git log --oneline --graph --all

git switch main

git merge --ff-only feature/profile

git log --oneline --graph

```



\*\*Explanation:\*\* Rebases feature/profile on top of the latest main branch. Then fast-forwards main to include the rebased feature commits, maintaining linear history.



\## Q18 – Conflict in the Middle of a Rebase



\*\*Final content in pricing.c:\*\*



```c

\#define DISCOUNT\_RATE 15

```



\*\*Commands to resolve and continue:\*\*



```bash

git add pricing.c

git rebase --continue

```



\*\*Command to cancel the rebase:\*\*



```bash

git rebase --abort

```



\*\*Explanation:\*\* Stages the resolved file and continues the rebase. If the developer wants to cancel, git rebase --abort restores the state before the rebase began.



\## Q19 – Merge or Rebase on a Shared Branch?



\*\*Decision: Use Merge.\*\*



\*\*Justification:\*\*



Merge is the correct approach because the feature/api branch has already been shared with three developers. Rebasing would rewrite existing commit history and could create problems for teammates who have already pulled the branch. Merging preserves the shared history without rewriting existing commits.



\*\*Git commands:\*\*



```bash

git fetch origin

git merge origin/main

git push origin feature/api

```



\*\*Explanation:\*\* Fetches the latest remote changes, merges origin/main into feature/api, and pushes the updated feature branch to GitHub.



If conflicts occur, resolve them, stage the files, and complete the merge before pushing.



\## Q20 – Release Week: Feature Branch to Production



\*\*Step 1 – Create and switch to the feature branch:\*\*



```bash

git switch main

git switch -c feature/invoice

```



\*\*Step 2 – Add invoice changes and commit:\*\*



```bash

git add invoice.c

git commit -m "Add invoice generation"

```



\*\*Step 3 – Fetch and merge the latest main changes:\*\*



```bash

git fetch origin

git merge origin/main

```



\*\*Step 4 – Resolve the conflict in invoice.c:\*\*



Edit invoice.c and keep both developers' changes. Remove all conflict markers and ensure the combined code is valid.



```bash

git add invoice.c

git commit

```



\*\*Step 5 – Push the feature branch:\*\*



```bash

git push -u origin feature/invoice

```



\*\*Step 6 – Switch to main and update it:\*\*



```bash

git switch main

git pull --ff-only origin main

```



\*\*Step 7 – Merge the feature with a merge commit:\*\*



```bash

git merge --no-ff -m "Merge feature/invoice into main" feature/invoice

git push origin main

```



\*\*Step 8 – Delete the completed feature branch:\*\*



```bash

git branch -d feature/invoice

git push origin --delete feature/invoice

```



\*\*Explanation:\*\* Creates the invoice feature on a separate branch, incorporates the teammate's latest changes, resolves the conflict while preserving both changes, and pushes the completed feature. Finally, it merges the feature into main with a visible merge commit and deletes the local and remote feature branches.

