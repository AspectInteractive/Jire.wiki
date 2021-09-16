# Updating the Repo

Run the below commands in order. First check what changes are being pushed:

`git diff`

Next add all the files to the pending commit

`git add .`

Then commit with a <message> describing what has changed (don't put the < and >)

`git commit -m <message>`

Finally push your changes. If there are conflicts you may need to use the `-f` flag, but do so carefully

`git push`

# Squashing Commits

To squash commits, run `git rebase -i HEAD~n` where 'n' is the number of commits you want to squash. Note that newer commits (lower in the list) will be squashed to older commits (higher in the list), rather than the other way around. Use the word 'squash' instead of 'pick' for each of the commits, save *& quit file (:wq), then update the commit message and finally run `git push`.

# Getting the latest changes from OpenRA

This requires SmartGit or similar, as you do *not* want to take changes that overwrite our changes. Please refer to https://github.com/OpenRA/OpenRA/wiki/Contributing for full details on how to do this. You will need to run the below commands

`git fetch upstream`

`git rebase upstream/bleed`

Now you can try to push using `git push`, but most likely this will not work, so you will need to use SmartGit to make the changes, being careful not to overwrite any existing changes. Unfortunately there is no process for this, as it varies depending on what the changes are. But SmartGit needs to be used to make this push to ensure no important changes are overwritten.