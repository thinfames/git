# Git

## What I know about Git

### Setup

Simplest way on Windows: `winget install --id Git.Git -e --source winget`

Documentation: [Install](https://git-scm.com/install/)

Pro Git: [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### First Steps

```
git config --global user.name "User Name"
git config --global user.email username@example.com
git config --global init.defaultBranch main
git config --global --list
git config --list --show-origin
```

Documentation: [git-config](https://git-scm.com/docs/git-config)

Pro Git: [First-Time Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

### Help

```
git --help
git <verb> -h
git <verb> --help #= git help <verb>
```

Documentation: [git-help](https://git-scm.com/docs/git-help)

Pro Git: [Getting Help](https://git-scm.com/book/en/v2/Getting-Started-Getting-Help)

### Version Control Systems

#### Centralized Version Control Systems

A single server contains all the versioned files, clients check out files from that central place.

![Centralized version control diagram](/assets/images/centralized.svg)

#### Distributed Version Control Systems

Every client checks out a full mirror of the repository, including its full history. Every clone is a full backup of all the data.

![Distributed version control diagram](/assets/images/distributed.svg)

Pro Git: [About Version Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)

#### Delta-based Version Control

The classic way VCSs store information is as a list of file-based changes. They store a set of files and the changes made to the base version of each file over time.

![Delta-based version control diagram](/assets/images/deltas.svg)

#### Snapshot-based Version Control

Git thinks of its data more like a stream of snapshots. To be efficient, if files have not changed, Git just stores a link to identical files it has already stored.

![Snapshot-based version control diagram](/assets/images/snapshots.svg)

#### The Three States

Git has three main states that your files can reside in: *modified*, *staged*, and *committed*.

The working tree is a single checkout of one version of the project. These files are pulled out of the compressed database in the Git directory and placed on disk for you to use or modify.

The staging area is a file, generally contained in your Git directory, that stores information about what will go into your next commit. Its technical name in Git parlance is the “index”, but the phrase “staging area” works just as well.

The Git directory is where Git stores the metadata and object database for your project. This is the most important part of Git, and it is what is copied when you *clone* a repository from another computer.

![Working tree, staging area, and Git directory](/assets/images/areas.svg)

Pro Git: [What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

### Getting a Git Repository

You get a local Git repository either by turning an existing directory into one with `git init` or by copying an existing repository with `git clone`.

#### Initializing a Repository

```
PS D:\playground> mkdir my_project

    Verzeichnis: D:\playground

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d----          14.12.2026    16:31                my_project

PS D:\playground> cd .\my_project\
PS D:\playground\my_project> git init
Initialized empty Git repository in D:/playground/my_project/.git/
PS D:\playground\my_project> git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

#### Cloning an Existing Repository

```
PS D:\playground> git clone https://github.com/github/training-kit my_clone
Cloning into 'my_clone'...
remote: Enumerating objects: 20991, done.
remote: Counting objects: 100% (13/13), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 20991 (delta 6), reused 1 (delta 1), pack-reused 20978 (from 2)
Receiving objects: 100% (20991/20991), 359.79 MiB | 13.29 MiB/s, done.
Resolving deltas: 100% (12576/12576), done.
PS D:\playground> cd .\my_clone\
PS D:\playground\my_clone> git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Recording Changes to the Repository

![The lifecycle of the status of your files](/assets/images/lifecycle.svg)

### Cheat Sheets

![State Flow](/assets/images/state-flow.svg)

Documentation: [Git Cheat Sheet](https://git-scm.com/cheat-sheet)

GitHub: [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

Text and figures taken from [*Pro Git*](https://git-scm.com/book) by Scott Chacon and Ben Straub, licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-ncsa/3.0). This guide is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
