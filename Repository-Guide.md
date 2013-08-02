This page explains the philosophy and technical points to deal with Git repositories.

There are three levels for sharing a repository:
 * [private repository](#localr): this is a local only repository on your computer, for small tools that are not interesting to others, or for a very first draft of a project.
 * [shared repository](#sharedr): this is a repository you want to be able to share with a few colleagues or your advisor, e.g. for papers or drafts of projects, or to backup your project if you are working with a laptop.
 * [public repository](#publicr): a public repository allows you to benefit from some peer-reviewing of your code by other developers, to make your code accessible outside (if you give the address), and to give visibility to your work in particular once you have left.

Don't be shy and don't hesitate to create a public repository for the real projects you are working on.

<a name="localr"/>
### Local repository

Creating a local repository is very easy with git, and you should create one for every project you are working on more than a few hours. Even if you work alone on the project, the development history is very helpful when you break your code, branches are very useful when you want to try out something, etc.

    $> cd <folder-to-versionize> # or mkdir
    $> git init
    $> git add file1 file2 ... # for all source files
    $> git commit

<a name="sharedr"/>
### Shared repository

Create the remote repository, in your home folder:

    $> cd <repo-location>
    $> mkdir <repo-name> && cd <repo-name>
    $> chgrp <yourgroup> . && chmod a+s . # if you want people from different groups pushing to it
    $> git --bare init --shared=group
    $> echo "Project-Title\nExtensive description" > description

By convention, the 'description' file should contain the project name alone on the first line (as shown above). You can add an optional, extensive project description starting from the second line.


Create the local repository, if not already existing (on your work machine), the same way than a [Local repository](#localr):

    $> cd <folder-to-versionize>
    $> git init
    $> git add file1 file2 ... # for all source files
    $> git commit


Associate repositories together and push (in local repository):

    $> git remote add origin ssh://<username>@<server>/home/<username>/<repo-location>/<repo-name>
    $> git fetch origin
    $> git config branch.master.remote origin
    $> git config branch.master.merge refs/heads/master
    $> git push origin master


You're done, you can now do whatever you want with the distant and the local repositories (clone, push, pull...)

<a name="publicr"/>
### Public repository

Try [Github](https://github.com/)
