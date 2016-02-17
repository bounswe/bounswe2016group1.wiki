## Git Versioning System Basics

### Getting a Git Repository

* git-init  - Create an empty Git repository or reinitialize an existing one
* git-clone - Clone a repository into a new directory, get a copy of an existing Git repository

### Recording Changes to the Repository

* git-status     - Show the working tree status, show which files are in which state
* git-diff       - Show changes between commits, commit and working tree, etc
* git add        - Track files, stage files, do other things like marking merge-conflicted files as resolved
* git add "FILE" - Begin tracking a file named FILE
* git commit     - Record changes to the repository
* git-rm         - Remove files from the working tree and from the index
* git-mv 	       - Move or rename a file, a directory, or a symlink

### Viewing the Commit History

* git-log        - Show commit logs, time-limiting options such as --since and --until are very useful

### Undoing Things

* git commit --amend - Takes your staging area and uses it for the commit
* git-reset 	   - Reset current HEAD to the specified state
* git-checkout       - Switch branches or restore working tree files

### Working with remotes

* git remote – Lists the shortnames of each remote handle that the user has specified
* git remote add <shortname> <url> - Adds a new remote Git repository as a shortname
* git fetch <shortname> - Fetchs all information from that shortnamed repository
* git remote show [remote-name] - Shows information of that paritcular remote
* git remote rename <old-name> <new-name> - Changes the remote’s shortname

### Tagging

* git tag – Lists the available tags
* git tag –a <tag-name> - Creates an annotated tag
* git tag <tag-name> - Creates a lightweight tag
* git push origin [tag-name] – Pushs tags to a shared server

### Aliases

* git config --global alias.<alias-name> <command> - Creates a global alias for the specified command