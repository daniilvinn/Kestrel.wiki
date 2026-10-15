## Logs

Kestrel never prints over its UI. It logs to
`%LOCALAPPDATA%\kestrel\state\logs\kestrel.<date>.log`, one file per day, keeping the last 7.

Set the level with the `KESTREL_LOG` environment variable before starting `ks`:

```powershell
$env:KESTREL_LOG = "debug"
$env:KESTREL_LOG = "ks_app::input=trace"    # log every key event the terminal delivers
```

When you report a bug, attach the relevant part of the log and say which terminal and version of
Windows you use.

## Display

**Icons show as boxes or question marks.** The terminal font is not a Nerd Font. Install one (for
example JetBrainsMono Nerd Font) and select it in Windows Terminal under
**Settings > Profiles > Appearance > Font face**, or set `icons = "unicode"` or `"ascii"`. See
[Icons](Configuration#icons).

**Images are blocky.** The terminal does not support a graphics protocol, so Kestrel uses half
blocks. Windows Terminal 1.22 or later supports Sixel. Check the log for
`image protocol detected=...`, and force a protocol with `[preview] image_protocol` if detection
picks the wrong one.

**There is no preview pane.** It needs a terminal at least 80 columns wide. `w` forces it on or off,
and `[preview] enabled` sets the default.

**Colours look wrong.** On terminals without truecolor, colours are mapped to the 256-colour
palette. In a custom theme, `bg = "reset"` uses the terminal's own background. See [[Themes]].

## Keys

**A key does nothing.** The terminal probably did not deliver it as a distinct key; `ctrl-enter` is
the usual one. Use the alternative (`ctrl-o` instead of `ctrl-enter`) or rebind the command (see
[[Key Bindings]]). To see what the terminal sends, set `KESTREL_LOG=ks_app::input=trace`.

**A rebinding is ignored.** The status line shows an error after **Reload config** if the key or the
command id is wrong. Command ids are listed in
[docs/keymap.md](https://github.com/daniilvinn/Kestrel/blob/main/docs/keymap.md). Binding a prefix
such as `g` removes every `g ...` default.

**Shortcuts stop working with a non-Latin layout.** They should not: `ctrl-` and `alt-` shortcuts
follow the physical key. If one does not, please open an issue with the trace log.

## Shell integration

**`Q` does not change the directory.** The `k` function is not loaded, or Kestrel was started as
`ks` instead of `k`. Check with `Get-Command k` in PowerShell, or `type k` in bash. Add the line
from [[Shell Integration]] to your profile and open a new terminal.

**Opening a folder still starts File Explorer after `ks --set-default`.** Check that the command
printed a success message. If you moved `ks.exe` since, run `ks --set-default` again.

**The window opened by `--set-default` has the wrong font or no PowerShell icon.** It uses Windows
Terminal's "Windows PowerShell" profile, or the "PowerShell" profile when PowerShell 7 is
installed. Set the font in that profile, or in **Defaults**. After installing or removing
PowerShell 7 or Windows Terminal, run `ks --set-default` again.

## Files

**OneDrive files do not preview or show up in search.** Online-only placeholders are never
downloaded by preview or search. They show a cloud glyph. Open the file, or make it available
offline, to preview it.

**Search skips some files.** Binary files, files over 10 MB and cloud placeholders are skipped and
counted in the footer. Gitignored and hidden files are skipped unless you toggle them (`alt-g`,
`alt-.` in find file, or `[files] show_ignored` / `show_hidden`).

**An empty card reader or DVD drive shows a dialog.** It should not; Kestrel suppresses those
dialogs. Please report it.

**A configuration mistake.** Kestrel keeps working with the defaults and shows the error on the
status line. Fix the file and run **Reload config**.

## Claude Code

See [Claude Code Integration: Problems](Claude-Code-Integration#problems).

## Still stuck?

Search the [issues](https://github.com/daniilvinn/Kestrel/issues) or open a new one with the log,
your terminal and your Windows version.
