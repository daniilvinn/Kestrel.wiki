Kestrel can run your installed [Claude Code](https://claude.com/claude-code) next to the file
list. You can hand it files and line ranges as `@` mentions, let it see and steer the explorer
through MCP tools, and review every file it edited.

> Kestrel is not affiliated with or endorsed by Anthropic. It launches the Claude Code CLI you
> installed yourself, on your own subscription.

<img src="https://raw.githubusercontent.com/daniilvinn/Kestrel/main/docs/img/claude.png" alt="Claude Code running in a pane below the file list with two files sent as mentions" width="800">

## Setup

1. Install Claude Code, and make sure `claude` is on your `PATH` (or set `[claude] binary` in
   `config.toml`).
2. Run `claude` once and sign in with `/login` using your Claude Pro or Max account.
3. In Kestrel, press `c`.

Nothing else is needed. You do not have to register an MCP server or a hook.

## Keys

| Keys | Action |
|---|---|
| `c` | open Claude in an embedded pane |
| `g w` | open Claude in a Windows Terminal split pane instead |
| `ctrl-\` | move the keyboard between the explorer and the pane (`[claude] focus_key`) |
| `C` | send the marked files (or the file under the cursor) as `@` mentions |
| `V` | in the text preview: select lines with `j` `k`, then `C` sends `@path#Lstart-end` |
| `alt-=` / `alt--` | grow / shrink the pane |
| `g p` | move the pane between the bottom and the right |
| `shift-pageup` / `shift-pagedown` | scroll the pane's history |
| `g r` | resume this project's last Claude session |
| `g X` | close the pane and end its process |
| `g a` | **Claude changes**: files Claude edited, with their `git diff` |

In **search contents** (`ctrl-f`), `alt-m` marks hits and `alt-c` sends them to the pane as
`@path#Lnn` mentions.

Kestrel never sends a prompt itself. Mentions are typed into Claude's input, and you write and send
the message.

## Claude changes

Every file Claude edits through its `Edit`, `Write`, `MultiEdit` or `NotebookEdit` tools gets a `◆`
in the file list. `g a` lists them; select one to see its `git diff`.

## Your subscription, never API billing

Kestrel only starts your own, unmodified `claude` CLI:

- It never uses the Anthropic API or the Agent SDK, and never passes `--bare`.
- It never reads, copies or stores credentials.
- Every `claude` it starts has these variables removed from its environment:
  `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN`,
  `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX` and `CLAUDE_CODE_USE_FOUNDRY`. The list is
  `[claude] strip_env`.
- Before each launch, `claude auth status` must report a claude.ai login. If it reports an API key,
  a dialog warns you that the session would bill that key, and nothing starts unless you press `y`.

## Nothing is installed behind your back

The MCP server and the edit hook are passed to each launch with `--mcp-config` and `--settings`.
Nothing is added to your Claude configuration, and no `.mcp.json` is ever written into your
projects.

## MCP tools

Claude Code started by Kestrel gets an MCP server named `kestrel` (`ks mcp`). It talks to the
running Kestrel over a named pipe that is private to that process. Its tools are:

| Tool | What it does |
|---|---|
| `get_selection` | the marked files, the file under the cursor and the current folder |
| `search_files` | fuzzy search over Kestrel's cached file index |
| `search_contents` | a content search |
| `list_dir` | a folder listing |
| `reveal` | moves the explorer cursor to a path, so you see what Claude is talking about |

A `PostToolUse` hook for `Edit|Write|MultiEdit|NotebookEdit` runs `ks hook`, which tells Kestrel
which file was touched.

### Using the server outside Kestrel

To have the server in sessions you start yourself as well, run:

```powershell
claude mcp add --scope user kestrel -- ks mcp
```

Its tools then answer "Kestrel is not reachable" in those sessions, because only sessions started
by Kestrel know the pipe.

## Problems

- **"Would bill your API key":** `claude auth status` reported an API key. Run `claude`, use
  `/login` and sign in with your Pro or Max account.
- **`claude` not found:** put it on `PATH` or set `[claude] binary` to its full path.
- **`g w` does nothing:** it needs Windows Terminal; use `c` for the embedded pane.

See also [[Troubleshooting]].
