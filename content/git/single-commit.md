# single commit

- adds current changes to last commit
- this is only for one person repos !

- use when all edits in changes state (none staged):

```sh
project=""
path="/home/atari-monk/atari-monk/project/$project"

git -C "$path" add . && \
git -C "$path" commit --amend --no-edit && \
git -C "$path" push --force
```

- use for staged edits:

```sh
project=""
path="/home/atari-monk/atari-monk/project/$project"

git -C "$path" commit --amend --no-edit && \
git -C "$path" push --force
```

## project input

Instead of manually setting the `project` variable, enter the project name when running the script.

**For all unstaged changes:**

```sh
read -rp "Project: " project
path="/home/atari-monk/atari-monk/project/$project"

git -C "$path" add . && \
git -C "$path" commit --amend --no-edit && \
git -C "$path" push --force
```

**For staged changes:**

```sh
read -rp "Project: " project
path="/home/atari-monk/atari-monk/project/$project"

git -C "$path" commit --amend --no-edit && \
git -C "$path" push --force
```

Now simply run the script and enter the project name when prompted.

## one liner

```bash
read -rp "Project: " p && git -C "/home/atari-monk/atari-monk/project/$p" add . && git -C "/home/atari-monk/atari-monk/project/$p" commit --amend --no-edit && git -C "/home/atari-monk/atari-monk/project/$p" push --force
```

## shell function

**Even shorter:** Turn it into a shell function and reuse it:

```bash
gfix() { read -rp "Project: " p && git -C "/home/atari-monk/atari-monk/project/$p" add . && git -C "/home/atari-monk/atari-monk/project/$p" commit --amend --no-edit && git -C "/home/atari-monk/atari-monk/project/$p" push --force; }
```

Add that to `~/.bashrc` (or `~/.zshrc`) with `code ~/.bashrc`, reload your shell with `source ~/.bashrc`, and then just type:

```bash
gfix
```

**Note:** `--force` can overwrite remote history. Consider `--force-with-lease` for a safer push.
