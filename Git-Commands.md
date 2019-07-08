# Untrack files already added to git repository based on .gitignore

You have already added/committed some files to your git repository and you then add them to your .gitignore; these files will still be present in your repository index. How to fix?

### Step 1: Commit all your changes
Before proceeding, make sure all your changes are committed, including your .gitignore file.

### Step 2: Remove everything from the repository
`git rm -r --cached .`

* rm is the remove command
* -r will allow recursive removal
* –cached will only remove files from the index. Your files will still be there.
* The . indicates that all files will be untracked. You can untrack a specific file with git rm --cached foo.txt

### Step 3: Re add everything
`git add .`

### Step 4: Commit
`git commit -m ".gitignore fix"`

Finally, Push the changes to your remote to see the changes effective there.