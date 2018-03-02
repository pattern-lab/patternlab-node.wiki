> Install `lerna` globally: https://github.com/lerna/lerna

1. Merge PRs to `master` as ready

...

2. `git checkout master`
3. `git fetch`
4. `git pull`

**WHILE IN PRE-RELEASE MODE ONLY**

```
lerna publish --allow-branch dev --skip-npm --conventional-commits --preid=alpha --independent --cd-version prerelease
```

**AFTER STABLE**

```
lerna publish --skip-npm --conventional-commits --independent
```
5. push tags to origin if they and the CHANGELOGs look right
6. `npm publish` each package

Evaluate if we can remove `--skip-npm`







