\# Part 1 – Git Fundamentals



\## Q1 – Starting Version Control for a Billing Project



```bash

git init -b main

git status

```



\*\*Explanation:\*\* Initializes a new Git repository with `main` as the first branch. The status command displays all three files as untracked.



\## Q2 – Configuring Identity and Making the First Commit



```bash

git config --global user.name "Arjun Kumar"

git config --global user.email "arjun@example.com"

git add index.html style.css

git commit -m "Add initial landing page"

```



\*\*Explanation:\*\* Configures the global Git username and email, stages both files, and creates the first commit.



\## Q3 – Committing Only the Finished Work



```bash

git add attendance.py report.py

git commit -m "Add attendance report"

git status

```



\*\*Explanation:\*\* Only attendance.py and report.py are committed. notes.txt remains modified and unstaged.



\## Q4 – Joining a Team by Cloning the Repository



```bash

git clone https://github.com/techsoft/inventory-system.git inventory

cd inventory

git log --oneline

```



\*\*Explanation:\*\* Clones the repository into a folder named inventory and displays the commit history in one-line format.



\## Q5 – Publishing a Local Project to GitHub



```bash

git remote add origin git@github.com:karthik/library-app.git

git push -u origin main

git remote -v

```



\*\*Explanation:\*\* Connects the local repository to GitHub, pushes the main branch, and sets the upstream branch for future push and pull operations.



\## Q6 – Push Rejected: Syncing with Teammates



```bash

git fetch origin

git log --oneline main..origin/main

git merge origin/main

git push origin main

```



\*\*Explanation:\*\*

\- `git fetch origin` downloads remote changes without merging.

\- `git log` displays commits available on the remote but not locally.

\- `git merge origin/main` combines remote changes with local changes.

\- `git push origin main` uploads the combined result.



\## Q7 – Keeping Passwords and Build Files Out of Git



\*\*Content of .gitignore:\*\*



```gitignore

config.env

/build/

\*.log

!audit.log

```



\*\*Git commands:\*\*



```bash

git status

git add .gitignore main.c utils.c audit.log

git commit -m "Add source files and gitignore"

```



\*\*Explanation:\*\* The .gitignore file prevents config.env, build/, debug.log, and error.log from being tracked. The exception `!audit.log` allows audit.log to be tracked.



\## Q8 – A Password Was Already Committed



```bash

git rm --cached config.env

git commit -m "Stop tracking config.env"

git push origin main

```



\*\*Why did .gitignore alone not work?\*\*



Git was already tracking config.env before it was added to .gitignore. The .gitignore file does not automatically stop tracking previously committed files.



\*\*What should Rahul do about the exposed password?\*\*



He should immediately change or rotate the exposed database password because deleting the file in a later commit does not remove it from previous Git history.



\## Q9 – Moving from HTTPS to SSH



```bash

ssh-keygen -t ed25519 -C "rahul@example.com"

eval "$(ssh-agent -s)"

ssh-add \~/.ssh/id\_ed25519

cat \~/.ssh/id\_ed25519.pub

ssh -T git@github.com

git remote set-url origin git@github.com:rahul/payroll.git

git remote -v

```



\*\*Explanation:\*\* Generates an SSH key pair, starts the SSH agent, adds the private key, displays the public key, tests the GitHub connection, and changes the remote URL to SSH.



The public key must first be added to GitHub under Settings → SSH and GPG keys. Never share the private key.



\## Q10 – Fixing the Last Commit Before Pushing



```bash

git add login.css

git commit --amend -m "Add login page"

git log -1 --oneline

```



\*\*Why should this not be used on an already-pushed shared commit?\*\*



Amending changes the commit hash and rewrites Git history. Other developers may already have based their work on the original commit, which can cause synchronization problems.

