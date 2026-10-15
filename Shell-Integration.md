## Quit and cd (`Q`)

A program cannot change the directory of the shell that started it. Kestrel's `Q` ("quit and
cd") therefore goes through a small shell function named `k`. It runs `ks`, and when you press
`Q`, it changes your shell's directory to the folder you were browsing. `q` always leaves the
shell where it was.

### PowerShell

This works for both PowerShell 7 and Windows PowerShell 5.1. Open your profile with
`notepad $PROFILE` (create the file if it does not exist) and add:

```powershell
ks --print-shell-init pwsh | Out-String | Invoke-Expression
```

Open a new terminal and start Kestrel with `k`. `Get-Command k` shows whether the function is
loaded.

### bash or zsh (including Git Bash)

Add this to `~/.bashrc` or `~/.zshrc`:

```sh
eval "$(ks --print-shell-init bash)"
```

`k` passes its arguments through to `ks`, so `k C:\Projects` works too.

## A Windows Terminal profile for Kestrel

Add this to the `profiles.list` array of Windows Terminal's `settings.json`. Replace the GUID
with a new one from `[guid]::NewGuid()`:

```json
{
    "guid": "{6b2f1d3e-84a0-4c57-9e1b-3d5a7c9f0e21}",
    "name": "Kestrel",
    "commandline": "pwsh.exe -NoLogo -NoExit -Command k",
    "startingDirectory": "%USERPROFILE%"
}
```

- Use `powershell.exe` instead of `pwsh.exe` for Windows PowerShell 5.1.
- Use `"commandline": "ks.exe"` if you do not need `Q` to change the shell's directory. The tab
  then closes when you quit.

## Default file manager

`ks --set-default` makes Kestrel the default file manager for your Windows account. Kestrel then
starts in a new PowerShell window instead of File Explorer when you:

- open a folder or a drive from the desktop, the Start menu, a download prompt or another program
- press Win+E

```powershell
ks --set-default     # folders, drives and Win+E open Kestrel
ks --unset-default   # back to File Explorer
```

No administrator rights are needed, because everything is written per user under
`HKCU\Software\Classes`. Explorer stays one right-click away as **Open** in the context menu.

**Which window opens.** With Windows Terminal installed, Kestrel opens in a new Terminal window
with Terminal's PowerShell profile, so you get your own font, colours and icon. It runs
PowerShell 7 (`pwsh`) when it is on your `PATH`, otherwise Windows PowerShell. Your PowerShell
profile is loaded and the `k` function is set up for you, so `Q` leaves the window as a
PowerShell prompt in the folder you quit in. `q` leaves it in the folder you opened. Without
Windows Terminal, Kestrel uses a classic console window.

**When to run it again.** The registration points at the `ks.exe` you ran it with. Run
`ks --set-default` again after you:

- move `ks.exe`
- install or remove Windows Terminal or PowerShell 7

**Undoing it.** `ks --unset-default` restores exactly what was there before, including another
file manager's registration. It leaves alone anything a different program changed in the
meantime.
