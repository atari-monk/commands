# single commit

I am using this in projects where i dont need history and override one existing commit evry time something is added.

- adds current changes to last commit
- this is only for one person repos !

- use when all edits in changes state (none staged):

```bash
project=""
path="/home/atari-monk/atari-monk/project/$project"

git -C "$path" add . && \
git -C "$path" commit --amend --no-edit && \
git -C "$path" push --force
```

- use for staged edits:

```bash
project=""
path="/home/atari-monk/atari-monk/project/$project"

git -C "$path" commit --amend --no-edit && \
git -C "$path" push --force
```

- this can also be used to ammend last commit message with

```bash
git -C "$path" commit --amend -m "your new commit message" && \
```

This is only for referance. Based on this py script was written and aliased in bash as `gfix`.
