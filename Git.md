## 1. Undo bad merge and remove the duplicate commits

In case you mess up by performing a merge and end up with a lot of duplicate commits, or if you for some reason, just want to revert to a particularly old point in the history, you can do so by:
```
git reset --hard <commit sha>
```
then,
```
git push --force
```

NOTE: This is a really dangerous command with no way to get back the lost commits, however this does reset the branch to the state it was at the time of the selected commit. Use with caution.

## 2. To update local branches after someone else rebased

I develop concurrently on two virtual machines, for configuration purposes. As a result, I frequently rebase on one machine and need the changes to appear on the other without difficulty.

Suppose my branch is named `feature/my-feature-branch`. After finishing the rebase on the first VM, I do a git fetch on the second. The following message appears:
```
$ git status
On branch feature/my-feature-branch
Your branch and 'origin/feature/my-feature-branch' have diverged,
and have 21 and 24 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
```
Well, don't do a git pull, because then you end up with a meaningless merge commit after quite a bit of fussing.

Instead, run
```
git rebase -i origin/feature/my-feature-branch
```
Once the text editor pops up, delete all commits, and replace it with the following (this makes it so the rebase completes without any commits being kept).
```
exec echo test
```
If you do have commits that need to be kept, then those can be applied here. In either case, the rebase will complete, and now both machines are in sync again, as evidenced by:
```
$ git pull
Already up-to-date.
$ git push
Everything up-to-date
```
https://stackoverflow.com/a/51071376

## 3. To update the local list of remote branches:
```
git remote update origin --prune
```

## 4. Git workflows:
https://blog.programster.org/git-workflows

## 5. When you have fucked a branch due to rebase, cherry-pick your commits on a new branch

https://mattstauffer.com/blog/how-to-merge-only-specific-commits-from-a-pull-request/

## 5. When using wsl 2

Use this:
```
[user]
	email = mailatharvasharma@gmail.com
	name = Atharva Sharma
[credential]
	helper = /mnt/e/Git/mingw64/libexec/git-core/git-credential-manager.exe
[core]
	editor = code --wait
```

## 6. Push Branch to Another Branch

In some cases, you may want to push your changes to another branch on the remote repository.

In order to push your branch to another remote branch, use the “git push” command and specify the remote name, the name of your local branch as the name of the remote branch.
```
$ git push <remote> <local_branch>:<remote_name>
```
For more details, [read](https://devconnected.com/how-to-push-git-branch-to-remote/).

## 7. To delete all branches except the one that is checked out

`git branch | grep -v "(^\*)" | xargs git branch -d`

To exclude certain branches:
`git branch | grep -v "(^\*|branch-1|branch-2)" | xargs git branch -d`

Note: `-d` deletes only branches that have been fully-merged. To delete un-merged branches too, use `-D`.

Read more [here](https://nickymeuleman.netlify.app/blog/delete-git-branches)

## 8. To deal with situations where the git is not initialized in VSCode

```bash
$ find .git/objects/ -size 0 -delete
$ git pull
```
Backup is recommended.
Find the answer [here](https://stackoverflow.com/a/31647691).

## 9. Git: Could not resolve host github.com

Fix:

```
git config --global --unset http.proxy
```

https version:

```
git config --global --unset https.proxy
```

See the full answer [here](https://stackoverflow.com/a/28303453)

## 10. How to update a git tag

```
1) Create a branch with the tag
	git branch {tagname}-branch {tagname}
	git checkout {tagname}-branch

2) Include the fix manually if it's just a change .... 
	git add .
	git ci -m "Fix included"
    or cherry-pick the commit, whatever is easier
	git cherry-pick  {num_commit}
	
3) Delete and recreate the tag locally
	git tag -d {tagname}
	git tag {tagname}

4) Delete and recreate the tag remotely
	git push origin :{tagname} // deletes original remote tag
	git push origin {tagname} // creates new remote tag
		
5)  Update local repository with the updated tag (suggestion by @wyattis)
	git fetch --tags

This is based on https://gist.github.com/739288 thanks to nickfloyd for it
```