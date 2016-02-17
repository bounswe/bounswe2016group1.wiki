## Git Versioning System Basics

### Getting a Git Repository

git-init  - Create an empty Git repository or reinitialize an existing one

git-clone - Clone a repository into a new directory, get a copy of an existing Git repository

### Recording Changes to the Repository

git-status     - Show the working tree status, show which files are in which state

git-diff       - Show changes between commits, commit and working tree, etc

git add        - Track files, stage files, do other things like marking merge-conflicted files as resolved

git add "FILE" - Begin tracking a file named FILE

git commit     - Record changes to the repository

git-rm         - Remove files from the working tree and from the index

git-mv 	       - Move or rename a file, a directory, or a symlink

### Viewing the Commit History

git-log        - Show commit logs, time-limiting options such as --since and --until are very useful

### Undoing Things

git commit --amend - Takes your staging area and uses it for the commit

git-reset 	   - Reset current HEAD to the specified state

git-checkout       - Switch branches or restore working tree files
