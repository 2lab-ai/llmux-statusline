# llmux-statusline

llmux-statusline is a single Bash script that adds a status line to Claude Code.
It shows your model, remaining context, working directory, Git changes and weekly
rate limits. It runs on macOS, Linux and WSL.

```bash
curl -fsSL https://2lab-ai.github.io/llmux-statusline/install.sh | bash
```

With [llmux](https://github.com/2lab-ai/llmux) connected, the line can look like this.

```
Fable 5 high | ctx 66% left 660k/1.0M | ~/work/demo | main* ↑5 +313,-120 | CLD(10) 7d: 212% 7df: 292% | CDX(3) 7d: 243%
```

## Do I need llmux?

No. The script shows your session’s remaining weekly capacity and reset time
when Claude Code reports them.
With llmux, the status line shows the remaining capacity across your Claude and
Codex accounts instead.

## Why can the weekly percentage exceed 100%?

llmux-statusline adds the remaining percentages for each account in a group.
If three Claude accounts each have 50% left, you see `CLD(3) 7d: 150%`.
The maximum for those three accounts is 300%.

## Segments

| Segment | Example | Meaning |
|---|---|---|
| Model | `Fable 5 high` / `sol[1m] max fast` | Model + effort level + `fast` when fast mode is on |
| Context | `ctx 66% left 660k/1.0M` | Remaining context %, colored (green/yellow/red by usage), + remaining/total tokens |
| Directory | `~/work/demo` | cwd, `~`-relative, truncated to last 2 components when deep |
| Git | `main* ↑5 ↓6 +313,-120` | Branch, `*` dirty, ahead/behind upstream, diff line stats vs HEAD (staged+unstaged) |
| Rate limits | see below | llmux fleet sums, or the session's own 7d window |

## The llmux segment (rightmost)

The script detects whether the session is routed through an llmux daemon by looking at
`ANTHROPIC_BASE_URL`:

- **Routed through llmux** → it asks the daemon (`llmux status --json`, local or `--remote`)
  and shows the **total remaining capacity** for each account group:

  ```
  CLD(3) 7d: 150% 7df: 150% ↻1d2h | CDX(1) 7d: 96% ↻1d2h
  ```

  - `CLD(3)` means three Claude accounts. At 0%, their weekly capacity is exhausted.
  - `7df` is effective remaining — the windows are coupled: a full 7df (Fable weekly)
    window costs ~50% of the 7d budget, so per account `rem7df_eff = min(rem7df, 2 × rem7d)`.
    A 7d-exhausted account contributes 0% on both windows even when its own 7df window
    looks fresh.
  - The status line omits the 5-hour window. [llmux dropped `five_hour`](https://github.com/2lab-ai/llmux/pull/273),
    and the script ignores it when older daemons send it.
  - A **cold** (never-used) account has no window data yet and counts as 100% remaining.
  - **auth-failed** and operator-**paused** accounts serve nothing and are excluded from
    both the sums and the `(N)` count.
  - `CDX(1)` means one Codex account. Only its 7-day window is shown.
  - `↻1d2h` after each group = time until the **soonest 7-day reset** among that
    group's usable accounts. Tiers: `1d2h` (dim), `17h10m` (<1 day, bright),
    `17m10s` (<1 hour, red — and the text inverts on alternating refreshes as a
    blink; the phase comes from the wall clock, `(epoch/5s) parity`, so any number
    of concurrent sessions polling every ~5s blink in step with zero shared state).
  - Colors mirror the llmux TUI: group labels use llmux's group colors (CLD magenta,
    CDX cyan) and the percentages use its gauge levels on the fleet average (sum/N) of
    remaining — yellow ≤30%, red ≤10%, green otherwise.

- **Plain Claude session** (no llmux) → the session's own weekly window as
  reported by Claude Code, in the same remaining terms, with its reset countdown:

  ```
  7d: 55% ↻3d4h
  ```

  The countdown urgency/blink tiers are the same in both modes. A fable weekly
  window is shown automatically if it ever appears in the payload, with the same
  coupling cap (`rem7df_eff = min(rem7df, 2 × rem7d)`). A `five_hour` the harness
  may still send is ignored.

If the llmux CLI is missing or the daemon returns no usable data, the script
falls back to the session’s weekly limits. For local URLs, it also falls back
when the daemon’s port differs from the port in `ANTHROPIC_BASE_URL`.
If Claude Code provides no weekly data, the status line omits that segment.

## Install

```bash
curl -fsSL https://2lab-ai.github.io/llmux-statusline/install.sh | bash
```

Works on macOS, Linux, and WSL. `jq` is auto-installed when a package manager is
available (brew / apt / dnf / pacman / apk); the `llmux` CLI is only needed for the
llmux segment (the script degrades gracefully without it).

From a clone instead:

```bash
git clone https://github.com/2lab-ai/llmux-statusline.git
cd llmux-statusline && ./install.sh
```

`install.sh` copies `statusline.sh` to `~/.claude/statusline-command.sh` and sets in
`~/.claude/settings.json` (a `.bak` backup is written first):

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline-command.sh",
    "refreshInterval": 5,
    "padding": 0
  }
}
```

For a manual install, copy the script and add the same settings by hand.
Restart Claude Code or open a new session to see the status line.

## Configuration

| Env var | Default | Meaning |
|---|---|---|
| `LLMUX_STATUSLINE_BIN` | `llmux` | llmux CLI binary to invoke |
| `LLMUX_STATUSLINE_CACHE_TTL` | `10` | Seconds the git segment (per cwd) and the llmux status (per daemon) are reused across sessions; one that took longer than a second to compute is reused for 10 times as long as it took, up to 10 minutes; `0` turns the cache off |
| `LLMUX_STATUSLINE_CACHE_DIR` | `${XDG_CACHE_HOME:-~/.cache}/llmux-statusline` | Where that shared cache lives |
| `LLMUX_STATUSLINE_REFRESH_WAIT` | `1` | Seconds a statusline waits for the refresh it started before it prints what it has |
| `LLMUX_STATUSLINE_LOCK_STALE` | `600` | Seconds after which a refresh that is still running is stopped; a leftover staging file this old (at least 3 s) is removed |

Claude Code runs the statusline every few seconds in every open session, so it is
built to start as few processes as possible. With a warm cache a refresh starts
`bash` plus one `jq`. One session per cwd and per llmux daemon refreshes the cache;
the others reuse it, so the git segment can lag the working tree by the TTL.

The refresh runs in a process of its own, detached from the statusline that
started it. This matters in a large or slow repository: Claude Code cancels a
statusline that is still running at the next refresh, so a `git status` that
takes longer than `refreshInterval` would never finish, and every open session
would keep starting new ones. Until the refresh is done, sessions print the last
value; from one minute on they add its age, for example `main* (3m ago)`. With no
value yet they print `git …`. The llmux
countdowns are aged from the moment llmux answered, so they stay accurate to
about a second. The cache is used only in a directory owned by you; a foreign
or symlinked directory just turns it off, and then every refresh of every session
runs git itself. The default directory is created
mode 700. If you point `LLMUX_STATUSLINE_CACHE_DIR` somewhere else, make that
directory private yourself (`chmod 700`, owned by you, no ACLs granting others
write): the script cannot check its mode or ACLs without starting a process.

Remote daemons work out of the box: when `ANTHROPIC_BASE_URL` points at a non-local host,
the script queries it via `llmux status --json --remote host:port`.

## Try it without installing

```bash
echo '{"model":{"display_name":"Fable 5"},"effort":{"level":"high"},"fast_mode":false,
      "context_window":{"context_window_size":1000000,"current_usage":{"input_tokens":340000}},
      "workspace":{"current_dir":"'"$PWD"'"},
      "rate_limits":{"seven_day":{"used_percentage":45}}}' | bash statusline.sh
```

## License

MIT — see [LICENSE](LICENSE).
