## Git cheatsheet
[:link:  atlassian-git-cheatsheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

## Basic git commands
* `git status` - Get current status of branch/workspace
  * Will also show changed files
* `git pull` - Get latest changes from remote repository (GitLab)
* `git add .` - Stage/Add changes to be commited
  * `.` - current directory. Using this command from the local git repository root folder will commit everything
  * `git add filename.java` - Will add only specific file
* `git commit` - Commit changes
  * NB! Needs `-m` option for the commit message. E.g. `git commit -m "My Commit Message"`
* `git push` - Push locally commited changes to the remote repository

## Git Branching commands
* `git checkout <myBranch>` - Switch workspace between different branches
  * E.g. `git checkout master`
* `git branch` - Lists all already present branches
* `git branch <myNewFeatureBranch>` - Creates a new local branch
  * `git checkout -b <myNewFeatureBranch>` - Shorthand for `git branch <myNewFeatureBranch>` + `git checkout <myNewFeatureBranch>`
* `git branch -d <myNewFeatureBranch>` - Deletes specified local branch

__origin/myFeatureBranch ?__ 
* `origin` means that git is referring to the remote branch
* `origin` = GitLab repository

Rename git branch<br>
-----------------<br>
git checkout <old_name><br>
git branch -m <new_name><br>
git push origin -u <new_name><br>
git push origin --delete <old_name><br>

Reset master branch<br>
-------------------<br>
git checkout master<br>
git reset --hard origin/master<br>

Change last commit message after push on remote branch<br>
------------------------------------------------------<br>
git commit --amend -m "New commit message"<br>
git push --force<br>

Merge remote branch into local branch<br>
-------------------------------------<br>
git fetch origin aRemoteBranch<br>
git checkout aLocalBranch<br>
git merge origin/aRemoteBranch<br>

## Git rebasing (step-by-step)
(Starting workspace in feature branch)
1. `git commit -m "My Work In Progress Commit"` - Commit unfinished/pending changes
2. `git checkout master`
3. `git pull`
4. `git checkout <myFeatureBranch>`
5. `git pull --rebase . master`
6. Ensure that git printed `Successfully rebased and updated ...` message => All good!
7. `git push -f` - __Use with caution! One of the times when it's allowed to use push command with__ `-f`__,__ `--force` __option!__

__git pull --rebase . master ?__
* `git pull --rebase` - command to start rebasing current branch
* `.` - first parameter => specifies our local repository
* `master` - second parameter => specifies onto what branch the current branch will be rebased
* Conclusion: Rebase onto our local master branch

## CONFLICTS
After `git pull --rebase . master`:

Got message `CONFLICT`, `Automatic merge failed`, `Merge conflict in filename.java` etc.
1. Refer to git message and find files where conflicts take place
2. Find in code:
* `<<<<<<< HEAD`
  * This is the code from master branch
* `=======`
  * This is the code from your feature branch
* `>>>>>>> myFeatureBranch` + shortened hashcode of the commit and message
3. Decide which part will remain in the final result
4. Remove `<<<<<<< HEAD`, `=======`, `>>>>>>> myFeatureBranch` from code - they will cause errors
5. Check if final version is working
6. `git add .` or `git add filename.java`
7. Reccomended: `git status` - ensure that git is happy with your changes and wants you to `git rebase --continue`
8. `git rebase --continue`
9. `git push -f` - __Use caution, but this needs__ `-f` __option.__ Git won't let you push otherwise

## Additional git commands
* `git log` - List commits
  * `--oneline` - option to shorten commit logs => `git log --oneline`