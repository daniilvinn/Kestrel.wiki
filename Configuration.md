Kestrel writes a fully commented `config.toml` on first run. To change a setting, uncomment it,
edit it, save, and run **Reload config** from the command palette (`:`). There is no need to
restart.

A mistake in the file never stops Kestrel from starting. Kestrel falls back to the defaults and
shows the error on the status line. Unknown keys are rejected on purpose, so a typo is reported
instead of silently ignored.

## Files and folders

| Path | Content |
|---|---|
| `%APPDATA%\kestrel\config.toml` | settings and key overrides (`g c` opens the folder) |
| `%APPDATA%\kestrel\themes\*.toml` | your themes, see [[Themes]] |
| `%LOCALAPPDATA%\kestrel\state\` | bookmarks, visit history, Claude sessions |
| `%LOCALAPPDATA%\kestrel\state\logs\` | logs, see [[Troubleshooting]] |

The `KESTREL_CONFIG_DIR` and `KESTREL_STATE_DIR` environment variables move these folders, for
example for a portable install on a USB stick.

## Every setting with its default

The same text, with more comments, is
[docs/config.example.toml](https://github.com/daniilvinn/Kestrel/blob/main/docs/config.example.toml).
A test keeps that file valid.

```toml
theme = "ember"          # "ember" (dark), "paper" (light) or a file themes\<name>.toml
icons = "nerd"           # "nerd" | "unicode" | "ascii"

[sort]
key = "name"             # "name" | "size" | "mtime" | "ext"
reverse = false
dirs_first = true

[files]
show_hidden = false      # dotfiles and hidden/system files
show_ignored = false     # gitignored files in find/search
size_base = 1024         # 1024 (KiB-style) or 1000 (SI)

[preview]
enabled = true
image_protocol = "auto"  # "auto" | "halfblocks" | "sixel" | "kitty" | "iterm2"
max_bytes = 262144       # read at most this much of a text file
max_lines = 2000

[layout]
list_percent = 40        # width of the list pane, 10..=90
parent_column = false    # the parent-directory column (P), needs 100 columns

[editor]
open = ""                # empty: $VISUAL, then $EDITOR, then "code", then "notepad"
open_at_line = "code -g {file}:{line}"   # {file} and {line} are substituted
terminal = "auto"        # "auto" | "always" | "never": suspend Kestrel while the editor runs

[ui]
which_key_delay_ms = 300

[claude]
binary = ""              # empty: look `claude` up on PATH
strip_env = [            # removed from every claude process
    "ANTHROPIC_API_KEY", "ANTHROPIC_AUTH_TOKEN", "CLAUDE_CODE_OAUTH_TOKEN",
    "CLAUDE_CODE_USE_BEDROCK", "CLAUDE_CODE_USE_VERTEX", "CLAUDE_CODE_USE_FOUNDRY",
]
pane_position = "bottom" # "bottom" | "right"
pane_percent = 40        # share of the screen body, 15..=85
focus_key = 'ctrl-\'     # focus toggle between the explorer and the pane
```

Key bindings go in `[keymap.<context>]` tables, see [[Key Bindings]].

## Editor

`e` opens the file in your editor. Kestrel tries `[editor] open`, then `$VISUAL`, then `$EDITOR`,
then `code`, then `notepad`.

With `terminal = "auto"`, known terminal editors (vim, nvim, hx, nano, micro, ...) run inside the
terminal while Kestrel is suspended. Everything else (code, notepad, ...) starts detached.
`"always"` and `"never"` force one behaviour.

`open_at_line` is used when you open a content-search hit with `enter`. A value other than the
default is treated as the whole command line, for example:

```toml
[editor]
open_at_line = "nvim +{line} {file}"
```

## Icons

The default `icons = "nerd"` needs a [Nerd Font](https://www.nerdfonts.com/), for example
JetBrainsMono Nerd Font or Cascadia Code NF. In Windows Terminal, select it under
**Settings > Profiles > Appearance > Font face**.

Without a Nerd Font the icons show as boxes. Set `icons = "unicode"` or `"ascii"` instead. To try
the sets for the current session only, run **Switch icon set** from the palette.

## Image previews

Image previews use Sixel (Windows Terminal 1.22+), Kitty or iTerm2 graphics when the terminal
supports them, and half blocks otherwise. At start-up, Kestrel asks the terminal which protocol it
supports, waiting at most 250 ms. The answer is logged as `image protocol detected=...`.

To force a protocol:

```toml
[preview]
image_protocol = "sixel"   # "auto" | "halfblocks" | "sixel" | "kitty" | "iterm2"
```

## Preview limits

The preview reads at most `max_bytes` of a text file and shows at most `max_lines` lines. Raise
them for long files, or lower them on a slow network drive. The preview pane only appears on
terminals 80 or more columns wide. `list_percent` sets how much of the width the list takes.
