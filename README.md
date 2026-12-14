# Git

## What I know about Git

### Setup

All variants: [Install](https://git-scm.com/install/)

Simplest way on Windows: `winget install --id Git.Git -e --source winget`

### First Steps

```
git config --global user.name "User Name"
git config --global user.email username@example.com
git config --global init.defaultBranch main
git config --global --list
```

[git-config Documentation](https://git-scm.com/docs/git-config)

### Help

```
git --help
git <command> --help
```

### Version Control

Local Version Control Systems

Local VCSs have a database that keeps all the changes to files under revision control.

![Local version control diagram](/blob/main/assets/images/local.png)

Centralized Version Control Systems

A single server contains all the versioned files, clients check out files from that central place.

![Centralized version control diagram](/blob/main/assets/images/centralized.png)

Distributed Version Control Systems

Every client checks out a full mirror of the repository, including its full history. Every clone is a full backup of all the data.

![Distributed version control diagram](/blob/main/assets/images/distributed.png)

---

This guide is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Figures taken from [*Pro Git*](git-scm.com/book) by Scott Chacon and Ben Straub, licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-ncsa/3.0).
