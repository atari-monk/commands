# Markdown Commands

## Clipboard to Markdown Content

Creates a Markdown file in the specified project and destination folder using the contents of the system clipboard. Accepts the project path and relative file path as command-line arguments, automatically creates any missing directories, writes the clipboard contents to the file, indexes the destination folder (using the `-i` flag for documentation folders), and runs `gfix` with the project path as an argument.

```bash
clip-md
```

## Index Markdown Content and Commit

```bash
index content && gfix
```

```bash
index docs -i && gfix
```
