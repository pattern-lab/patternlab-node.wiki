> Install `lerna` globally: https://github.com/lerna/lerna

1. Merge PRs to `master` as ready

...

2. `git checkout master`
3. `git fetch`
4. `git pull`


# BE CERTAIN WE SHOULD RELEASE! EXPERIMENT WITH BELOW

5. `git checkout -b release-next`
5. `npm run changelog`
6. Update `CHANGELOG.md`
7. PR that final changeset
8. 2,3,4 again

**WHILE IN PRE-RELEASE MODE ONLY**

```
lerna publish --conventional-commits --preid=alpha --independent --cd-version prerelease
```

**AFTER STABLE**

```
lerna publish --conventional-commits --independent
```
9. push tags to origin if they and the CHANGELOGs look right






