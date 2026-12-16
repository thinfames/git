# Git

## What I know about Git

### Setup

Simplest way on Windows: `winget install --id Git.Git -e --source winget`

Documentation: [Install](https://git-scm.com/install/)

Pro Git: [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### First Steps

```bash
$ git config --global user.name "User Name"
$ git config --global user.email username@example.com
$ git config --global init.defaultBranch main
$ git config --global --list
user.name=User Name
user.email=username@example.com
init.defaultbranch=main
$ git config --list --show-origin
file:C:/Program Files/Git/etc/gitconfig diff.astextplain.textconv=astextplain
file:C:/Program Files/Git/etc/gitconfig filter.lfs.clean=git-lfs clean -- %f
file:C:/Program Files/Git/etc/gitconfig filter.lfs.smudge=git-lfs smudge -- %f
file:C:/Program Files/Git/etc/gitconfig filter.lfs.process=git-lfs filter-process
file:C:/Program Files/Git/etc/gitconfig filter.lfs.required=true
file:C:/Program Files/Git/etc/gitconfig http.sslbackend=schannel
file:C:/Program Files/Git/etc/gitconfig core.autocrlf=true
file:C:/Program Files/Git/etc/gitconfig core.fscache=true
file:C:/Program Files/Git/etc/gitconfig core.symlinks=false
file:C:/Program Files/Git/etc/gitconfig pull.rebase=false
file:C:/Program Files/Git/etc/gitconfig credential.helper=manager
file:C:/Program Files/Git/etc/gitconfig credential.https://dev.azure.com.usehttppath=true
file:C:/Program Files/Git/etc/gitconfig init.defaultbranch=master
file:C:/Users/apadefmathias/.gitconfig  user.name=User Name
file:C:/Users/apadefmathias/.gitconfig  user.email=username@example.com
file:C:/Users/apadefmathias/.gitconfig  init.defaultbranch=main
file:.git/config        core.repositoryformatversion=0
file:.git/config        core.filemode=false
file:.git/config        core.bare=false
file:.git/config        core.logallrefupdates=true
file:.git/config        core.symlinks=false
file:.git/config        core.ignorecase=true
```

Documentation: [git-config](https://git-scm.com/docs/git-config)

Pro Git: [First-Time Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

### Help

```bash
$ git --help
usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--no-lazy-fetch]
           [--no-optional-locks] [--no-advice] [--bare] [--git-dir=<path>]
           [--work-tree=<path>] [--namespace=<name>] [--config-env=<name>=<envvar>]
           <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   restore    Restore working tree files
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   diff       Show changes between commits, commit and working tree, etc
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   backfill   Download missing objects in a partial clone
   branch     List, create, or delete branches
   commit     Record changes to the repository
   history    EXPERIMENTAL: Rewrite history
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   reset      Set `HEAD` or the index to a known state
   switch     Switch branches
   tag        Create, list, delete or verify tags

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
See 'git help git' for an overview of the system.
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
$ mkdir my_project

    Verzeichnis: D:\playground

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d----          14.12.2026    16:31                my_project

$ cd .\my_project\
$ git init
Initialized empty Git repository in D:/playground/my_project/.git/
```

#### Cloning an Existing Repository

```
$ git clone https://github.com/github/training-kit my_clone
Cloning into 'my_clone'...
remote: Enumerating objects: 20991, done.
remote: Counting objects: 100% (13/13), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 20991 (delta 6), reused 1 (delta 1), pack-reused 20978 (from 2)
Receiving objects: 100% (20991/20991), 359.79 MiB | 13.29 MiB/s, done.
Resolving deltas: 100% (12576/12576), done.
```

### Recording Changes to the Repository

Determine which files are in which state with `git status`:

```
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

```
$ cd .\my_clone\
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Tracking new files with `git add`:

```
$ echo 'My Project' > README
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README

nothing added to commit but untracked files present (use "git add" to track)
$ git add README
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README
```

Changing a previously tracked file and then run `git status`:

```

$ echo "Contribution" >> file2
$ cat file2
2
Contribution
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file2
```

`git add` and then `git status`:

```
$ git add file2
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README
        modified:   file2
```

Changing a staged file:

```
$ echo "Next contribution" >> file2
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README
        modified:   file2

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file2

$ git add file2
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README
        modified:   file2
```

⚠️ `git add`: Rather “add precisely this content to the next commit” than “add this file to the project”.

Short status with `git status -s` or `git status --short`:

```
$ git status -s
A  README
M  file2
```

Seeing what has been changed but not yet staged with `git diff`. And what has been staged that is are about to be commited with `git diff --staged`.

```
$ echo "3rd contribution" >> file2
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README
        modified:   file2

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file2

$ git diff
diff --git a/file2 b/file2
index aaeaa6b..d900ea0 100644
--- a/file2
+++ b/file2
@@ -1,3 +1,4 @@
 2
 Contribution
 Next contribution
+3rd contribution
$ git diff --staged
diff --git a/README b/README
new file mode 100644
index 0000000..56266d3
--- /dev/null
+++ b/README
@@ -0,0 +1 @@
+My Project
diff --git a/file2 b/file2
index 0cfbf08..aaeaa6b 100644
--- a/file2
+++ b/file2
@@ -1 +1,3 @@
 2
+Contribution
+Next contribution
```

Every time you perform a commit, you’re recording a snapshot of your project that you can revert to or compare to later.

```
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README
        modified:   file2

$ git commit -m "My 1st commit"
[main 48d47dd] My 1st commit
 2 files changed, 4 insertions(+)
 create mode 100644 README
$ git status
On branch main
nothing to commit, working tree clean
```

Adding the `-a` option to the `git commit` command makes Git automatically stage every file that is already tracked before doing the commit, letting you skip the `git add` part:

```
$ echo "4th contribution" >> file2
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file2

no changes added to commit (use "git add" and/or "git commit -a")
$ git commit -a -m 'Commit without add'
[main caf6a0a] Commit without add
 1 file changed, 1 insertion(+)
$ git status
On branch main
nothing to commit, working tree clean
```

The `git rm` command removes a file from the staging area:

```
$ echo "Test File 3" > todel
$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        todel

nothing added to commit but untracked files present (use "git add" to track)
$ git add todel
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   todel

$ del todel
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   todel

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    todel

$ git rm todel
rm 'todel'
$ git status
On branch main
nothing to commit, working tree clean
```

If you modified the file or had already added it to the staging area, you must force the removal with the `-f` option:

```
$ echo "Test File 3" > todel
$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        todel

nothing added to commit but untracked files present (use "git add" to track)
$ git rm todel
fatal: pathspec 'todel' did not match any files
$ git add todel
$ echo "Later added text" >> todel
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   todel

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   todel
$ git rm todel
error: the following file has staged content different from both the
file and the HEAD:
    todel
(use -f to force removal)
$ git rm -f todel
rm 'todel'
$ git status
On branch main
nothing to commit, working tree clean
```

![The lifecycle of the status of your files](/assets/images/lifecycle.svg)

Pro Git: [Recording Changes to the Repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

### Cheat Sheets

![State Flow](/assets/images/state-flow.svg)

Documentation: [Git Cheat Sheet](https://git-scm.com/cheat-sheet)

GitHub: [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

Text and figures taken from [*Pro Git*](https://git-scm.com/book) by Scott Chacon and Ben Straub, licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-ncsa/3.0). This guide is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
