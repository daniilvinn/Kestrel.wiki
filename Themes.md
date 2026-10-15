Kestrel has two built-in themes:

- `ember`: dark, with a terracotta accent (the default)
- `paper`: light

Pick one with `theme = "paper"` in `config.toml`. To try them for the current session only, run
**Switch theme** from the command palette (`:`).

## Writing your own theme

1. Create `%APPDATA%\kestrel\themes\<name>.toml`. The name may contain letters, digits, `-` and
   `_`.
2. Set only the colours you want to change. Everything else is inherited from `base`.
3. Select it with `theme = "<name>"` in `config.toml`, or with **Switch theme**.

For example, three lines are enough to give `ember` a blue accent:

```toml
base = "ember"

[colors]
accent = "#6aa5d9"
```

`base` must be a built-in theme (`ember` or `paper`) and defaults to `ember`. A file named after a
built-in theme (`ember.toml`, `paper.toml`) replaces that built-in.

## Colour values

- `"#rrggbb"` or `"#rgb"`
- `"reset"`: the terminal's own colour. `bg = "reset"` lets your Windows Terminal background
  (including acrylic or a background image) show through.

On terminals without truecolor, the colours are mapped to the xterm 256-colour palette.

## Colour tokens

All 22 tokens of the `[colors]` table:

| Token | Used for |
|---|---|
| `bg`, `fg` | background and normal text |
| `fg_dim`, `fg_muted` | secondary and tertiary text |
| `accent`, `accent_fg` | the accent colour and text drawn on it |
| `selection_bg` | the cursor row |
| `border`, `border_focus` | pane borders, and the border of the focused pane |
| `dir`, `exec`, `symlink`, `hidden` | directories, executables, links, hidden files |
| `success`, `warning`, `error` | status messages |
| `git_added`, `git_modified`, `git_untracked`, `git_ignored`, `git_conflict` | git glyphs |
| `match` | the matched characters in filters, find file and search |

## Syntax colours

The `[syntax]` table sets the colours of code in the preview pane. Unset keys are derived from the
colour tokens:

| Key | Default |
|---|---|
| `keyword` | `accent` |
| `string` | `success` |
| `comment` | `fg_muted` |
| `function` | `dir` |
| `type` | `warning` |
| `number` | `symlink` |
| `constant` | `git_untracked` |
| `operator`, `punctuation` | `fg_dim` |

## A complete example

[docs/theme.example.toml](https://github.com/daniilvinn/Kestrel/blob/main/docs/theme.example.toml)
sets every key. A test loads it, so it always matches what the program accepts. Copy it as a
starting point.

After editing a theme file, run **Reload config** from the palette to see the change.
