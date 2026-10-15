A ten-minute tour of the keys you use every day. It assumes Kestrel is installed
([[Installation]]). Open a terminal in a project folder and start `ks` (or `k`, after
[[Shell Integration]]).

Two keys work everywhere and are worth remembering first:

- `?` opens the **help**, which lists every key binding. Type `/` in it to filter.
- `:` opens the **command palette**, which lists every command with its key. Type to filter, then
  `enter` to run the command.

`esc` closes any overlay, leaves a mode or clears the marks.

## 1. Move around

<img src="https://raw.githubusercontent.com/daniilvinn/Kestrel/main/docs/img/main.png" alt="File list with git glyphs and a rendered Markdown preview" width="800">

| Keys | What |
|---|---|
| `j` `k` (or `↓` `↑`) | move the cursor down / up |
| `l` or `enter` | enter the directory, or open the file with its default app |
| `h` or `backspace` | go to the parent; the cursor lands on the folder you left |
| `gg` / `G` | top / bottom |
| `ctrl-d` / `ctrl-u` | half a page down / up |
| `ctrl-o` / `tab` | history back / forward |

Try this: go into a few folders with `l`, come back with `h`, then press `ctrl-o` to retrace your
steps.

After a prefix key such as `g` a **which-key** popup lists what can follow:

| Keys | Goes to |
|---|---|
| `~` or `g h` | your home folder |
| `g d` / `g D` | Downloads / Desktop |
| `g c` | Kestrel's config folder (`%APPDATA%\kestrel`) |
| `g /` | **This PC**: every drive with its label, file system and free space |

`h` on a drive root also goes to This PC.

## 2. Look before you open

On a terminal 80 or more columns wide, a preview pane shows the file under the cursor:
syntax-highlighted code, rendered Markdown, images, zip contents, a hex dump for binary files, or
folder contents.

| Keys | What |
|---|---|
| `J` / `K` | scroll the preview |
| `i` | switch between content and metadata (size, times, attributes, owner) |
| `w` | show or hide the preview |
| `P` | show or hide a parent-directory column (100+ columns) |
| `.` | show or hide hidden files |
| `S` then `n` `s` `m` `e` | sort by name, size, modified time or extension; again to reverse |

## 3. Find things

| Keys | What |
|---|---|
| `/` | filter this folder as you type. `enter` keeps the filter, `esc` clears it |
| `ctrl-p` or `f` | **find file**: fuzzy match on paths below this folder |
| `ctrl-f` or `s` | **search contents**: live grep across files |
| `z` | **frecency jump**: folders you visit often and recently |

In **find file**, `enter` takes you to the file's folder with the cursor on it. `ctrl-r` cycles
the scope (current folder, git root, home, drive).

In **search contents**, `enter` opens the hit in your editor at that line. `tab` switches to the
glob field (`*.rs`, `!target/**`). `ctrl-r` toggles regex, and `ctrl-w` toggles whole words.

<img src="https://raw.githubusercontent.com/daniilvinn/Kestrel/main/docs/img/search.png" alt="Search contents overlay with grouped hits and a preview of the hit" width="800">

## 4. Change files

Most file keys act on the **marked** entries, or on the entry under the cursor when nothing is
marked.

| Keys | What |
|---|---|
| `space` / `v` / `ctrl-a` | mark and move down / visual range / mark all |
| `y` `x` `p` | copy, cut, paste into the current folder |
| `a` | create a file; end the name with `/` for a folder (`src/util/` works) |
| `r` / `R` | rename / bulk rename in your editor |
| `d` | move to the Recycle Bin |
| `D` | delete permanently, after you type `yes` |
| `u` | undo the last rename, move, create or trash |
| `Y` | copy paths to the clipboard |
| `e` / `o` / `O` | open in your editor / with the default app / choose an app |

Try this: create a scratch file with `a`, rename it with `r`, move it to the Recycle Bin with `d`,
then press `u` to bring it back.

Copies, moves and deletes run as background jobs. `g j` shows their progress, speed and ETA. On a
name conflict a dialog asks whether to overwrite, skip, rename or keep both.

## 5. Tabs and bookmarks

| Keys | What |
|---|---|
| `t` / `1`..`9` / `ctrl-w` | new tab / switch to a tab / close the tab |
| `m` then a key | bookmark this folder under that key |
| `'` then the key | jump to the bookmark |
| `M` | list the bookmarks |

Bookmarks and visit history survive restarts.

## 6. Quit

- `q` quits and leaves your shell where it was.
- `Q` quits and changes your shell's directory to the folder you were in. This needs the `k`
  function, see [[Shell Integration]].

## Where next

- Make the keys your own: [[Key Bindings]]
- Change colours, icons and defaults: [[Configuration]], [[Themes]]
- Run Claude Code next to the file list: [[Claude Code Integration]]
- The complete key table:
  [docs/keymap.md](https://github.com/daniilvinn/Kestrel/blob/main/docs/keymap.md)
