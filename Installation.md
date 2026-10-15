## Requirements

- Windows 10 1809 or later, or Windows 11.
- A terminal: [Windows Terminal](https://aka.ms/terminal) is recommended. It supports Sixel image
  previews (1.22+) and is used by `ks --set-default` and the Claude split pane.
- A [Nerd Font](https://www.nerdfonts.com/) for the icons, for example JetBrainsMono Nerd Font or
  Cascadia Code NF. Without one, set `icons = "unicode"` or `"ascii"` (see [[Configuration]]).
- Optional: `git` on `PATH` for the branch and per-file status glyphs, and the `claude` CLI for
  the [[Claude Code Integration]].

## Download

1. Download `ks.exe`, or the zip that also contains the docs, from the
   [latest release](https://github.com/daniilvinn/Kestrel/releases/latest).
2. Put it in a folder on your `PATH`, for example `%USERPROFILE%\bin`.
3. Open a new terminal and run `ks --version`.

## From source

You need stable Rust with the MSVC toolchain (`stable-x86_64-pc-windows-msvc`) and the Visual
Studio Build Tools. See [BUILD.md](https://github.com/daniilvinn/Kestrel/blob/main/BUILD.md) for
the details.

```powershell
cargo install --git https://github.com/daniilvinn/Kestrel ks-app --locked
# or, from a clone:
cargo install --path crates/ks-app --locked
```

This installs `ks.exe` into `%USERPROFILE%\.cargo\bin`.

## First run

```powershell
ks              # open the current directory
ks C:\Users     # open a directory (a file opens its parent)
```

On the first run Kestrel writes a commented `%APPDATA%\kestrel\config.toml`.

Next steps:

- Set up the `k` shell function so `Q` leaves your shell in the folder you browsed:
  [[Shell Integration]].
- Learn the everyday keys: [[Getting Started]].

## Updating and uninstalling

To update, replace `ks.exe` with the new release, or run the `cargo install` command again. If
you used `ks --set-default` and the path of `ks.exe` changed, run `ks --set-default` again.

To uninstall:

1. If you made Kestrel the default file manager, run `ks --unset-default` first.
2. Delete `ks.exe`.
3. Optionally delete `%APPDATA%\kestrel` (settings) and `%LOCALAPPDATA%\kestrel` (bookmarks,
   history, logs).
4. Remove the `ks --print-shell-init` line from your shell profile.
