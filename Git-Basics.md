### Getting a Repository

`git init`

`git clone <url>`

### Basic Flow

**Remember that each file in your working directory can be in one of two states: tracked or untracked**. Tracked files are files that were in the last snapshot; they can be unmodified, modified, or staged. Untracked files are everything else – any files in your working directory that were not in your last snapshot and are not in your staging area. When you first clone a repository, all of your files will be tracked and unmodified because Git just checked them out and you haven’t edited anything.

When we commit a file, the version of the file at the time we run `git add` command is committed.

![Lifecyle of status of files](https://git-scm.com/book/en/v2/images/lifecycle.png)

`git status -s`

`git status --short`

gives brief status of files.

```
MM tracked-added-modified.txt
M  tracked-added.txt
 M tracked-modified.txt
AM untracked-added-and-modified.txt
A  untracked-added.txt
?? untracked.txt
```
First letter shows staged area, second letter shows working tree area (First one is green, other one is red). For example AM means, file is untracted and it is added and it is modified after adding the file so there are changes not added to staged area.

### Gitignore

Glob patterns work: http://tldp.org/LDP/GNU-Linux-Tools-Summary/html/x11655.htm

Some examples:

```
# no .a files
*.a

# but do track lib.a, even though you're ignoring .a files above
!lib.a

# only ignore the TODO file in the current directory, not subdir/TODO
/TODO

# ignore all files in the build/ directory
build/

# ignore doc/notes.txt, but not doc/server/arch.txt
doc/*.txt

# ignore all .pdf files in the doc/ directory and any of its subdirectories
doc/**/*.pdf
```

GitHub maintains a fairly comprehensive list of good .gitignore file examples for dozens of projects and languages at https://github.com/github/gitignore if you want a starting point for your project.

### git diff

`git diff` for comparing working directory with staging area (last commit if file is not added to staged area before)

`git diff --cached` or `git diff --staged` for comparing stage area with the last commit

`git diff [--staged|--cached] [<filepath>]`

----

`git commit [-a] [-m <commit_message>]`

`git commit` opens core.editor to edit your commit message before committing files.

`git commit -a` adds modified files (tracked files) to stage area and then commits.

`git rm <path>` removes the file from working directory and index (so it is no longer tracked)

`git rm --cached <path>` removes the file from index only (it stays on working directory)

`git mv <source> <destination>` to rename or move a file