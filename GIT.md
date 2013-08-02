### Configuration

  * '''~/.gitconfig'''{{{
[user]
  name = Name Firstname
  email = <firstname.name@laas.fr>
[core]
  editor = /usr/bin/myeditor
}}}

==== Local repository management ====
  * % '''`git init`''' : create a local git repository for your project in your folder
  * % '''`git add <files|dirs>`''' (or just `git add .` for all files) : add new or modified files to the index
  * % '''`git commit [-m <msg>]`''' : commit the changes of the index to the repository
  * % '''`git commit -a`''' : commit the changes of the working files to the repository
  * % '''`git tag -a <tag-name> [-m <msg>]`''' : add a tag
  * % '''`git reset --hard [<commit-hash>]`''' : restore the working files to the latest commit, or given commit
  * % '''`git revert <commit-hash>`''' : revert the given commit (<commit> can be just the beginning of its hashcode)
  * % '''`git checkout <file>`''' : restore a working file to the last commited version
  * % '''`git checkout <commit>`''' : switch working files to the commit version, use '''`git checkout master`''' to go back to head

==== Branches ====
  * % '''`git checkout -b <branch-name>`''' : create a new branch
  * % '''`git checkout <branch-name>`''' : switch to the given branch
  * % '''`git branch [-a]`''' : list available branches (`-a` to list all branches, including distant branches)
  * % '''`git branch -D <branch-name>`''' : delete the given branch
  * % '''`git merge <branch-name>`''' : merge current branch with the given branch
  * % '''`git cherry-pick <commit-hash>`''' : apply the changes introduced by a given commit to the current branch
  * % '''`git rebase master`''' : rebase the branch on top of master, in order to merge master commits that were done after the branch was started (if you have to resolve conflicts, do "`git add .`" and "`git rebase --continue`" once you resolved conflicts for a commit)

==== Collaborative repository management ====
  * % Cf RepositoryGuide to create a shared git repository
  * % '''`git clone <repo-addr>`''' : copy the distant repository (<repo-addr> can be "http://<repo>" or "ssh://<user>@<repo>")
  * % '''`git pull [<repo-addr>]`''' : update from the distant repository (fetch and merge)
  * % '''`git pull --rebase [<repo-addr>]`''' : instead of merging your pending commits with the new ones on master, rebase your pending commits on the top of master ; it creates a cleaner tree and avoids artificial "merged" commits.
  * % '''`git stash ; git pull|rebase ; git stash apply`''': to pull or rebase when you have non-commited modifications ; store the modifs, pull or rebase, apply the modifs back
  * % '''`git push <repo-addr>`''' : send to the distant repository (needs ssh clone and write permissions)
  * % '''`git push [-u] origin <local-branch>[:<dist-branch>]`''' : push a local branch into a new distant branch (and track it if `-u`)
  * % '''`git checkout -b <local-branch> -t origin/<dist-branch>`''' : create a local branch to track a distant branch (so that you can pull/push with the distant branch) 

==== Info ====
  * % '''`git status`''' : show the status of the repository and the index
  * % '''`git log [--stat|-p] [<branch-name>]`''' : show the history of modifications
  * % '''`git diff [-w]`''' : show differences between working files and index (-w ignores whitespace changes) 
  * % '''`git diff --cached`''' : show differences between index and repository
  * % '''`git diff <commit-hash> <commit-hash>`''' : show differences between two arbitrary commits
  * % '''`git info <commit-hash>`''' : show the diff and message of the commit
  * % '''`git blame <file>`''' : show what revision and author last modified each line of the file
  * % '''`git diff [options] > <file-name>`''' : save the patch to a file
  * % '''`git apply <patch> [--index]`''' : apply a patch to the working tree, and optionally add the changes to the index
  * % '''`git format-patch -M origin/master`''' : create a git patch for your commits not yet pushed
  * % '''`git format-patch -M <first-commit-hash> [<last-commit-hash>]`''' : create git patches between two arbitrary commits
  * % '''`git am <patch>`''' : apply a commit created with "git format-patch"

=== Howtos ===

==== Creating a remote repository ====

Cf RepositoryGuide

==== Editing and collapsing commits ====

Edit the latest commit message:
{{{
git commit --amend
}}}

Edit any past commit message:
{{{
git rebase -i <latest-commit-to-keep>
#change "pick" to "edit" for all commits you want to change
#repeat for each commit to change :
git commit --amend # to change commit message
git rebase --continue # to go to next commit to change
}}}

Collapse the latest commits:
{{{
git reset --mixed <base-commit>
git commit -a
}}}

Collapse any past commits : 
{{{
git rebase -i <latest-commit-to-keep>
# change "pick" to "squash" for commits you want to collapse with the previous one
}}}

==== Archive generation ====
Create a tag and generate the corresponding archive for a release, for instance:
{{{
> git tag -m "release 0.3.2" 0.3.2
> git archive --format=tar --prefix=liboro-0.3.2/ 0.3.2 | gzip > liboro-0.3.2.tar.gz
}}}
