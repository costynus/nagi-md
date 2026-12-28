# .nagi::md

A terminal Markdown editor for local notes. Type on the left and see the
rendered preview on the right. Changes are saved automatically.

## Install

With Git and Go 1.25.8 or later, build the `nmd` command from source.
For example, on macOS or Linux:

```sh
git clone https://github.com/costynus/nagi-md.git
cd nagi-md
mkdir -p "$HOME/.local/bin"
go build -o "$HOME/.local/bin/nmd" .
export PATH="$HOME/.local/bin:$PATH"
```

If that directory isn't already on your `PATH`, add the export to your
shell profile. To try the editor without installing it, run `go run .`
from the repository instead.

## Write and reopen a note

1. Run `nmd` to create a note. Type a heading such as `# Shopping` and a list.
2. Press `Ctrl+C` with no text selected. The editor saves pending changes,
   exits and prints the note's 32-character hexadecimal ID.
3. Run `nmd list` to see up to ten recently modified notes, newest first,
   with their IDs and titles.
4. Run `nmd <id>`, replacing `<id>` with the ID from the previous step.
   The argument is a note ID, not a path to a Markdown file.

Notes are Markdown files in the `nagi-md` subdirectory of your user cache
directory. Back up notes you want to keep before clearing that cache.

## Editing

Start typing immediately and move with the arrow keys. There is no separate
Vim command mode or `:wq` step.

- Drag the mouse in the editor to select text.
- Press `Esc` to clear the selection.
- With text selected, `Ctrl+C` copies it and clears the selection instead
  of quitting. Press `Ctrl+C` again to exit.
