# Scenario

![image](https://github.com/NicolasGlassey/Labo/assets/5616312/e3b1cf9d-ffc5-4abf-adf2-c018a4753537)

# Step 01 - Fork Repository

![image](https://github.com/NicolasGlassey/Labo/assets/5616312/b102858c-40a7-403f-8aef-a3fe814f3d3a)

# Step 02 - Clone

```bash
λ git clone https://github.com/NicolasGlassey/Labo.git
```

```bash
Cloning into 'Labo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```

# Step 03 - Add remote

* List all remotes currently referenced in my local git

```bash
git remote -v
```

```bash
git remote -v
origin  https://github.com/NicolasGlassey/Labo.git (fetch)
origin  https://github.com/NicolasGlassey/Labo.git (push)
```

* Add upstream to my local repo

```bash
git add remote upstream https://github.com/CPNV-ES-MON1/Labo.git
```

* Check if the new upstream was added correctly

```bash
git remote -v
```

```bash
origin  https://github.com/NicolasGlassey/Labo.git (fetch)
origin  https://github.com/NicolasGlassey/Labo.git (push)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (fetch)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (push)
```

# Step 04 - Pull new content (from upstream)

```bash
git pull upstream main
```

```
From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html
```

# Step 05 - Create new content

Note: create a new file "help.html" on your local repo.

* Get the current status on local

```bash
git status
```

```bash
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        help.html

nothing added to commit but untracked files present (use "git add" to track)
```

* Staged new content

```
git add .
```

* Check the new status of "help.html" page

```bash
git status
```

```bash
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   help.html
```

* Commit help page to the local repo

```bash
git commit -m "feat: add help page"
```

```bash
[main bbfc1e8] feat: add help page
 1 file changed, 12 insertions(+)
 create mode 100644 help.html
```

* Check again the new status of the help page

```bash
git status
```

```
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

# STEP 06 Publish your code

```bash
git push
```

```bash
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 466 bytes | 466.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/NicolasGlassey/Labo.git
   117f0c1..bbfc1e8  main -> main
```

# Common Issues with git

* Try to execute a command outside a git repository

```
fatal: not a git repository (or any of the parent directories): .git
```

