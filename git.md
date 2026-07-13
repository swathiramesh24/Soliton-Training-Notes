# Complete Git Concepts
---
## Short Notes
- Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later.
- **Delta based version** control saves disk space by storing only the differences between file versions rather than the entire file.
- The **working tree** is a single checkout of one version of the project. The **staging area** is a file that stores information about what will go into your next commit. THe **Git directory** is where git stores the metadata and object database.
- Use `git diff` to see what you have changed but not yet staged. This compares what is in your working directory with whats in your staging area.
- The commits has SHA-1 checksum, author's name and email, date written and the commit message.

## Setup
1. git config --global user.name "[firstname lastname]"
2. git config --global user.email "[valid-email]"
---
## Initializing a repo in terminal and moving to GitHub
1. Open Git Bash
2. Move to a folder
3. Make a directory using the `mkdir` command
4. Now move into that directory
5. Run `git init` command to initialize the repository
6. Run `code .` to open the folder in the vs code
---
## Commands
| Syntax           |  Description        |
|------------------|---------------------|
| ls               | List contents       |
| open .           | opens the file explorer window |
| mkdir            | make directory  |
| clear            | clear terminal  |
| pwd              | Print Working Directory |
| ??               | Untracked file |

---
## Git Commands
|     Syntax       |     Description     |
|------------------|---------------------|
| git clone "url" | Clone a repository to local |
| git add         | Add files to the staging area|
| git commit       | Snapshot of the project  |
| git status       | Show modified files in working directory|
| git diff         | Diff of what is changed but not staged |
| git rm <file>    | Delete file  |
| git reset <file> | Unstage one file |
| git reset        | Unstage everything |
| git switch -c "name" | Creates a new branch and switch to that|
| git branch -d "name" | Delete a branch |
| git diff --staged | Compares staged changes to last commit | 
| git commit -a -m "" | Adds and commits |
|git rm --cached "name" | Keep file in working tree but remove it from from staging area | 
|git log | Lists the commits made in that repo in reverse chronological order | 
|git log --pretty| Changes the format of your commit history to make it clearer|
|git commit --amend | redo commit |

---
## Merging 
- Merging is combining the changes from one branch to another branch.
- In a project people will be working on different features so we create branches.
- After development these branches has to be attached to the main. 
- For merging we should be present in the destination branch and the branch which is the source should be given in branch name. `git merge source-branch`

  **Types of merging**
  1. Fast forward merge - There is no change in the main and when we merge the branch it simply moves the pointer.      

  2. Three way merge - There has been commits in both main and branch. Branches will be combined using a merge commit.

  - A conflict happens when Git cannot decide which change is correct. It usually occur between two commits. 
  - In this case we created a branch called "fy-26" commited changes and moved back to "finance" branch and commit changes there and merge fy-26. There we will get a conflict as there are changes in same file.
  - After resolving conflict we can add and commit the changes and push to the branch. 

  **Steps to follow**
  1. Switch to parent branch and pull the latest code.
  2. Create own feature branch
  3. Make changes and commit
  4. Push to the feature branch
  5. Switch to the parent branch and pull changes
  6. Merge the child commit in the parent commit after resolving conflict push to the parent branch.

## .gitignore files
- The `.gitignore` file tells Git which files or folders it should ignore. It uses a simple pattern matching rules called **glob patterns**
  1. Blank lines or lines starting with `#` are ignored.
  2. Standard glob patterns work recursively.
  3. Start with `/` to avoid recursion.
  4. End with `/`  to specify a directory.
  5. Negate a pattern using `!`.

### Glob patterns
| Pattern | Meaning |
|---------|---------|
| *   | matches zero or more characters |
| [abc] | matches any character inside the bracket | 
| ? | matches a single character |
| [0-9] | matches any character between them | 
| a/**/z | match nested directories |
