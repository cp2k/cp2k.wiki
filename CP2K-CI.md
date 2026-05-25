## Checks

The CI run the following checks:

### Git history contains merge commits

We want to keep the git history linear. So, please always use `git rebase` instead of `git pull`.

For some background info see:
- https://www.endoflineblog.com/gitflow-considered-harmful
- https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow

### Precommit failed

Some files do not follow the project's formatting or style conventions, such as code formatting, whitespace, or other pre-commit checks. You can run `./make_pretty.sh` to fix most of these issues automatically.