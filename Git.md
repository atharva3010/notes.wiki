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