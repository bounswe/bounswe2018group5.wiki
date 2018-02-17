# Git Tutorial

⚠️**Before Tutorial, WARNING!!!:**
<p align="center">
<img width="500px" src="https://drive.google.com/uc?export=download&id=1aWfd0sHxjE9pSQ9SzEZJ5FXg1FBTp4gH"></p>


***


✨Most awesome platform ever. :star2:

![](https://drive.google.com/uc?export=download&id=1BoE1Ol9MgNbQFUrKa9m96cUWqla9QYKv)
> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
> Git is easy to learn and has a tiny footprint with lightning fast performance. It outclasses SCM tools like Subversion, CVS, Perforce, and ClearCase with features like cheap local branching, convenient staging areas, and multiple workflows.

**Keywords:** version control, teamwork...

> “I’m an egotistical bastard, and I name all my projects after myself.
First Linux, now git.” – Linus

## Install and configure Git
You can install it [from](https://git-scm.com/downloads) for your platform.

* After installing Git, open a terminal and run these commands:
```
$ git config --global user.name "{Your Name}"

$ git config --global user.email "{Your Email}"
```

* For GitHub, also run this:

```$ git config --global user.username “{GitHub Username}”```

## Create local Git repository
Open a terminal in your repository directory, then run: 
``` 
$ git init
$ git add .
$ git commit -m "{Your Commit Message}"
```

## Status and commit
* With status, you can track your working tree status such as tracked&untracked files.

``` $ git status ```

* Commit records your changes to the repository. Before this, you should run ` $ git add ` command.

``` $ git commit -m "{Your Commit Message}" ``` 

Note: If you add `-a` option to this command, it adds all project to the commit.

## For more information 

* https://github.com/Rafase282/My-FreeCodeCamp-Code/wiki/Lesson-Save-your-Code-Revisions-Forever-with-Git 
* https://github.com/pluralsight/git-internals-pdf/releases/download/v2.0/peepcode-git.pdf
* https://git-scm.com/doc
* https://try.github.io/