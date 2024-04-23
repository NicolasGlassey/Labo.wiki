
Clink v1.6.12 is available.
- To apply the update, run 'clink update'.
- To stop checking for updates, run 'clink set clink.autoupdate off'.
- To view the release notes, visit the Releases page:
  https://github.com/chrisant996/clink/releases

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo
λ git clone https://github.com/NicolasGlassey/Labo.git
Cloning into 'Labo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo
λ git remote -v
fatal: not a git repository (or any of the parent directories): .git

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo
λ ls -la
total 4
drwxr-xr-x 1 Nicolas.GLASSEY 1049089 0 Apr 23 11:11 ./
drwxr-xr-x 1 Nicolas.GLASSEY 1049089 0 Apr 23 11:11 ../
drwxr-xr-x 1 Nicolas.GLASSEY 1049089 0 Apr 23 11:11 Labo/

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo
λ cd Labo\

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git remote -v
origin  https://github.com/NicolasGlassey/Labo.git (fetch)
origin  https://github.com/NicolasGlassey/Labo.git (push)

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git add remote upstream https://github.com/CPNV-ES-MON1/Labo.git
fatal: pathspec 'remote' did not match any files

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git remote -v
origin  https://github.com/NicolasGlassey/Labo.git (fetch)
origin  https://github.com/NicolasGlassey/Labo.git (push)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (fetch)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (push)

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git pull
Already up to date.

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git pull upstream
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 1.06 KiB | 72.00 KiB/s, done.
From https://github.com/CPNV-ES-MON1/Labo
 * [new branch]      main       -> upstream/main
You asked to pull from the remote 'upstream', but did not specify
a branch. Because this is not the default configured remote
for your current branch, you must specify a branch on the command line.

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git pull upstream main
From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        help.html

nothing added to commit but untracked files present (use "git add" to track)

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git add .

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   help.html


C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git commit -m "feat: add help page"
[main bbfc1e8] feat: add help page
 1 file changed, 12 insertions(+)
 create mode 100644 help.html

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 466 bytes | 466.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/NicolasGlassey/Labo.git
   117f0c1..bbfc1e8  main -> main

C:\Users\nicolas.glassey\OneDrive - Education Vaud\CPNV_ES\SYS\MON1\Labo\Labo (main -> origin)
λ