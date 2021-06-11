# Git
## Git Rebase Steps
1. `git checkout master`
2. `git pull`
3. `git checkout <branch>`
4. `git rebase master`
(resolve any conflicts)
5. `git push origin <branch> --force`