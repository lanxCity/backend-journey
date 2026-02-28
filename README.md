# Git Command Pattern

## NB: "git command --option arguments" (this can vary from one cmd to another)

## 1. "git config" - Used to configure settings such as Name, Email, Default Editor,Line Ending

### git config --global user.name (for email, user.email)

### git config --global core.editor - For vs code editor as default editor

### "git config --global -e" - To view the configuration on the editor

### "git config --global --unset-all" - to unset mistakenly typed configuration.

## 2. git init - To initialize a git repo

## 3. "git add" - To add the file into the staging area

### git add filename - Add a single file change to git directory

### git add . - To add all changes to the git directory

## 4. "git commit" - To permanently store the changes into the repository.

### git commit -m "Commit Message" - To commit changes with short message

### git commit -am "Commit Message" - To add and commit at same time.

## 5. git push - To push to the repository
