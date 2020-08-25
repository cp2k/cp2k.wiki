# Git Rebase

## Basics

We want a linear Git history, which is why you can't have any merge commits in Pull Request.
To keep you branch up-to-date (or get rid of the merge commit), use Git rebase instead of merge.

To update your branch or your master - assuming `origin` points to your fork and `upstream` to the offical CP2K repository, add the `--rebase` parameter to the `git pull` call:

```console
$ git pull --rebase upstream master
```

If you have pushed this branch already to your fork on a remote side (GitHub most likely), you then have to use force-push since the commits changed:

```console
$ git push --force
```

## Resolving conflicts

When resolving conflicts during a `Git Rebase` you have to keep in mind that when Git refers to changes as `theirs` or `remote`, this is actually what you have in the branch you are rebasing.

So, when running a `mergetool` using

```console
$ git mergetool
```

the right pane (the file is called `*.REMOTE`) is how the file looked after the current commit before the rebase, the left how it currently looks in `master` and the middle pane shows you its new content after this rebase.

If you know that you want to take all your changes (for example because you've created the file in this branch but you ran the prettifier in a previous commit in this rebase, therefore breaking your own commits), you can do:

```console
$ git checkout --theirs -- path/to/your/file
```

Likewise: if you know you want to discard your changes to a specific file  in this commit, use `--ours` instead.

## Updating after introduction of Git Submodules

With commit [aacf780](https://github.com/cp2k/cp2k/commit/aacf780) we are using Git Submodules to track the [separately developed DBCSR](https://github.com/cp2k/dbcsr). This requires a one-time upgrade of your current clones and forks:

```console
$ cd cp2k  # change to your CP2K clone
```

Update each of your branches using the following:

```console
$ git pull --rebase upstream master  # update the currently checked out branch to the current CP2K/master
$ git submodule update --init  # update and initialize the submodule support. After this, the folder `exts/dbcsr` should be populated
```

If you have Git >= 2.14, run the following **after** upgrading your branches in each of your clones to make sure that Git updates the `dbcsr` submodule automatically when switching branches or pulling updates.

```console
$ git config submodule.recurse true
```

This is a local (per local clone) setting and will never be reflected on your GitHub fork. You can make it global on your local machine (and therefore have to run it only once) by adding the `--global` flag:

```console
$ git config --global submodule.recurse true
```

If you have Git < 2.14, you will have to run the following from now on **everytime** after switching branches or pulling updates to ensure that the DBCSR submodule points to the correct version:

```console
$ git submodule update
```

## Git pre-commit hooks

Git pre-commit hooks are scripts which are automatically run between `git commit` and the commit actually being registered. In case of failure (like the prettify script changing a file to be committed or the conventions script finding a violation) the commit will be interrupted and you have to fix it.

The CP2K repository contains a configuration for the https://pre-commit.com/ project to manage its pre-commit hooks.

To install this project you need Python and the `pip` command (usually already installed). To install the `pre-commit` command itself, use `pip`:

```console
$ pip install pre-commit
```

Afterwards run the following **once** in your clone of CP2K (if you `clone` again you have to run this command again, but not when switching or creating branches):

```console
$ pre-commit install
```

Starting from this moment, `git` will automatically run all our required hooks on each commit on the files to be committed and refuse the commit if one or more of the checks failed.

*Notes*:

* Some of the checks may also modify the files. If that happens you should check the changes using `git diff` and then use `git add` to incorporate them into your commit before trying `git commit` again.
* The basic checks for Fortran- and Python-files do not require additional tools other than the `pre-commit` executable to be installed. For other filetypes like Markdown, C/C++ and Shell-scripts, the following are required:
    * for linting Markdown (`.md`): `node`, on Linux available via the package manager or installers on other platforms
    * for linting/reformatting C/C++: `clang-format`, on Linux available via the package manager or installers on other platforms
    * for checking Shell scripts: `shellcheck`, when running via `pre-commit` it can simply be installed via `pip install shellcheck-py`

### Troubleshooting

#### *Access Denied* or *Insufficient Permission* error when running `pip install pre-commit`

Use the `--user` option if you get an error message for not having sufficient permissions:

```console
$ pip install --user pre-commit
```

#### *Command not found* when running `pre-commit install`

You successfully installed the `pre-commit` package via `pip`, but when trying to run `pre-commit install` you get an error telling you that the command `pre-commit` could not be found.

Make sure that `$HOME/.local/bin` is in your `$PATH`:

```console
$ echo $PATH | grep '\.local'
```

If that is not the case, add it:

```console
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile
```

and logout and back in again.

#### I need to commit something ignoring the pre-commit hooks

Should you ever have to commit something bypassing the pre-commit hooks, add the `-n` option to `git commit`.