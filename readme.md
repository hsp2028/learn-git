

# Git Notes

## 1. Git Status

Used to check either the current dir is linked with directory or not.

## 2. git init 

One time per project. It initialize the connection of dir with git.

## 3. .git

A hidden folder to keep history of all files & sub folders.

## 4. dir -force 

Used to see hidden folders and files in powershell.

## 5. ls -la 

Used to see hidden folders and files in git bash.

## 6. ls 

Used to lists all the folder and files.

## 7. commit

Also remind as check points in game.

Write -> Add -> Commit // Flow of commiting the file.

## 8. Flow Diagram

Working Dir -> git add -> Stagging Area(Ready to commit) -> git commit -> Repo -> git push -> Github

## 9. New-Item Filename OR ni filename.txt 

Both are used to create files in powershell.


## 10. git add filename OR git add .

This command is used to add the untracked files to git.

## 11. git commit -m "  "

This command finally commit or save the files to our local database. It also needs some reference message using -m.

## 12. Repo or Repository 

This is one of the jargon which is use for directory or folder in git.

## 13. git log 

Used to give the git account configuration as well as the git repo information.

## 14. Atomic Commits

-> Keep commits centric to one feature, one component or one fix. Focused on one thing.

-> Present or past commit message. 
    => Depends {Present tense, imperative}
    => Give older to code base
    => Don't care

## 15. git config --global user.name "Your name"

Used to set the username in configuration.

## 16. git config --global user.email

Used to set the email in configutation.

## 17. git config --global core.editor "code --wait"

It configures VS Code as your global default text eidtor for Git.

## 18. git log --oneline

Gives log of git in one line.


## 19. .gitignore

Used to keep the data to hide or secure the sensitive informations from others.

## 20. cat .gitconfig

In Git Bash -> cat ~/.gitconfig
In PowerShell -> cat $HOME\.gitconfig
In CMD -> type %USERPROFILE%\.gitconfig

Used to view instantly global Git settings right inside your terminal screen.

## 21. Commit Behind the scenes

    1) Hash
       Parent->null<====|
       Information      |
    2) Hash             |
       Parent==========>|<==|
       Information          |
    3) Hash                 |
       Parent==============>|
       Information

## 22. git branch

Used to check the current branch we are working in.

## 23. Branches 

Like an alternative timeline (not from Dr. Strange)

You are always on some branch.

Is main really special?

## 24. git branch your-branch-name

It is used to create another branch.

## 25. git checkout your-branch-name || git switch your-branch-name

It is to switch to the required branch.

## 26. git branch

Used to see the list of branches and the pointer indicates the current branch.

## 27. Head 

Allows point to where a branch is currently at. 

Ex. ref: refs/heads/main => currently at main branch.

## 28. git branch bugfix
## 29. git switch bugfix

## 30. git switch -c dark-mode

Create a branch and move there.

## 31. git checkout -b pink-mode 

Create a branch and move there.

****Note:****
1. Commit before switching to another branch.
2. go to .git floder & checkout HEAD file.


## 32. git branch -d your-branch-name

Used to delete the branch.

## 33. Merging two branches using => git merge your-branch-name

It is used to merge the branches and make sure that you should head to the main branch and then try merging.

Not fast forward merge-> when two branches are merges after doing the work seperately on both the branches.

## 34. git diff

Informative commanding. Compare working with staging.

How to read diff: 
   a->File 1      b->File2 (same file over time)
   --- file1 Indicates changes in file. 
   +++ file2 Indicates changes in file. 
   Changes in lines and little preview fit.

## 35. git diff --staged/branch1 branch2/id1 id2

Used to see the modification within the same file during staging.

## 36. git stash (you can switch branches without staging and commiting)

->Create a repo, work and commit on main
->Switch to another branch and work
->Conflicting changes do not allow to switch branchm without commits

## 37. git stash pop 

To bring the temprory change you have made before switching the branch.

Also it can bring the changes to other branches as well.

## 38. git stash apply 

Apply change and keep them in stash.

## 39. git checkout you-desired-commit-id

We can go to the specific commited id.

And we can come back to present using "git checkout branchName or git reflog"

## 40. git checkout HEAD~2

Can go to last two commit back and can come back using "git checkout branchName or git reflog"

## 41. Git Rebase

Alternative way to merging.
Clean up tool. (clean up commits)

***Note*** 
Never run this command from main branch.

## 42. git branch -M main

It is used to change the branch name.

## 43. git remote -v

To check either we have remote repository or not

## 44. git remote add name address

To add the remote repository to our git.
Ex. git remote add origin https://github.com/hsp2028/learn-git.git
We can also change name of origin using -> git remote rename oldname newname

## 45. git push -u orignin main


-u => setup an upstream that allow you to run future command.

## 46. git push

Directly push the code to the origin main after setting -u (upstream) before.

## 47. git clone https://github.com/hsp2028/Codsoft.git

It makes a clone to our local memory.

## 49. git fetch 

It get information from remote repo to our local memory only, not to the work area. 

## 48. git pull

It get information from remote repository to our work area.

git pull = git fetch + git merge