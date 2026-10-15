# automation scripts

## log

args:

- positional
  - path - folder/log_file_name (only name, no extension)
  - text
  - use "" for multiple words
- flags
  - blank/-s/-e

```sh
python3 "$HOME/atari-monk/project/automation-scripts/src/log.py"
```

with input:

```sh
python3 "$HOME/atari-monk/project/automation-scripts/src/log_input.py"
```

for yt db:

```sh
python3 "$HOME/atari-monk/project/automation-scripts/src/yt_db.py"
```

## create project

args:

- positional
  - project name
  - project template

```sh
python3 "$HOME/atari-monk/project/automation-scripts/src/create_project.py"
```

## bash function

```bash
code ~/.bashrc
source ~/.bashrc
```

```bash
AUTOMATION="$HOME/atari-monk/project/automation-scripts/src"

log() {
python3 "$AUTOMATION/log.py" "$@"
}

logi() {
python3 "$AUTOMATION/log_input.py" "$@"
}

ytdb() {
python3 "$AUTOMATION/yt_db.py" "$@"
}

project() {
python3 "$AUTOMATION/create_project.py" "$@"
}
```
