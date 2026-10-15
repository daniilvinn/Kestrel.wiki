Every key in Kestrel can be rebound or unbound. The complete list of default keys and command ids
is [docs/keymap.md](https://github.com/daniilvinn/Kestrel/blob/main/docs/keymap.md), which is
generated from the program. Inside Kestrel, the help (`?`) and the command palette (`:`) always
show your current bindings.

## Rebinding

Add `[keymap.<context>]` tables to `%APPDATA%\kestrel\config.toml`. The key is a space-separated
key sequence, and the value is a command id:

```toml
[keymap.normal]
"ctrl-t" = "tab.new"          # add a binding
"d" = "file.delete"           # rebind an existing key
"q" = "none"                  # unbind
"m <char>" = "bookmark.set"   # <char> passes the next typed key to the command
"H" = "dir.parent"
"L" = "dir.enter"
```

Save the file, then run **Reload config** from the palette. There is no need to restart. A
mistake never stops Kestrel from starting: it keeps the defaults and shows the error on the status
line.

## Key names

- Single characters: `a`, `G`, `/`, `~`, `1`
- Named keys: `space`, `enter`, `esc`, `tab`, `backspace`, `delete`, `up`, `down`, `left`,
  `right`, `home`, `end`, `pageup`, `pagedown`, `f1`..`f12`
- Modifiers: `ctrl-` and `alt-`, for example `ctrl-p` or `alt-.`
- Sequences: keys separated by spaces, for example `"g g"` or `"g h"`

`ctrl-` and `alt-` shortcuts follow the key's position on the keyboard. They keep working with a
non-Latin layout such as Cyrillic.

## Contexts

Bindings belong to a context, the mode or overlay that is active:

| Context | Where |
|---|---|
| `normal` | the file list |
| `visual` | range selection (`v`); inherits every `normal` binding it does not override |
| `prompt` | one-line inputs such as rename and create |
| `filter` | the directory filter (`/`) |
| `finder` | find file (`ctrl-p`) |
| `grep` | search contents (`ctrl-f`) |
| `palette` | the command palette (`:`) |
| `help` | the help overlay (`?`) |
| `confirm` | yes/no questions |
| `jobs` | the jobs overlay (`g j`) |
| `claude` | the Claude pane |
| `bookmarks` | the bookmark list (`M`) |
| `jump` | the frecency jump (`z`) |
| `conflict` | the name conflict dialog |
| `pager` | command output (`!`) |
| `menu` | menus such as "open with" |
| `claude_changes` | the Claude changes view (`g a`) |

In the help and the palette, a command that exists only in one context shows its key with the
context, for example `ctrl-r (finder)`.

## Prefixes

Binding a prefix key on its own removes the longer defaults that start with it. For example,
binding `g` removes `g g`, `g h` and the other `g` sequences. The status line tells you when that
happens.

After a prefix, the which-key popup lists what can follow. `which_key_delay_ms` under `[ui]` sets
how long it waits before it appears (default 300 ms).

## Keys the terminal does not send

Some combinations, `ctrl-enter` being the usual one, are not delivered as distinct keys by every
terminal. If a key does nothing, use its alternative (`ctrl-o` for `ctrl-enter`) or bind the
command to another key. To see what the terminal sends, start Kestrel with
`$env:KESTREL_LOG = "ks_app::input=trace"` and read the log (see [[Troubleshooting]]).
