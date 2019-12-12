### Branching:
#### To check the current branch you're on:
```
git branch
```
#### To switch to a different branch:
```
git checkout "name of branch to switch to"
```

#### To create a new branch from the current branch you're on:

First:
```
git pull
```
This will make sure your current branch is up to date.

Next:
```
git branch "your new branch name"
```

To switch to the new branch, follow switching branches guideline above.

#### To create new branch and switch in one step:
```
git checkout -b "new branch name"
```

### Staging:

After making changes to code in your editor, stage your changes by running:
```
git add "name of file your made changes to, ex. index.js"
```
Then run:
```
git status
```

### Committing:

To commit your changes after staging them, run:
```
git commit -m "(enter a message about the changes you made)"
```
Keep the quotes, don't need the brackets

### Pushing:

After committing your changes, push to github:
```
git push
```

merge