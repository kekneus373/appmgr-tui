# appmgr — Developer Notes

Design decisions, architecture, and the debugging trail from the original
development sessions. Written down so the traps stay documented, not just fixed.

<details><summary><b>Prompt</b></summary>
<code>can you please write a bash tui for managing AppImages on my NixOS installation?
  they should be run by prepending `appimage-run` command to them (standard practice),
  and they don't need to be executable (you may add an option to remove +x permission for security).
  the script should list all downloaded apps in this directory, no matter what their versions are:<p></p>
$ ls *.AppImage
artcraft-launcher-0.20.9-linux-x86_64.AppImage filmcraft-0.21.1-linux-x86_64.AppImage<p></p>
you can ask me questions regarding the idea<p></p>
Beyond running an AppImage, which actions should the TUI include?
All of the above + file info
<p></p>
How should multiple versions of the same app be displayed?
Group by app name, expand versions
<p></p>
Any preference for the UI implementation?
whiptail/dialog-based
<p></p>
Should apps launch in the foreground or detached in the background?
Key to choose each time
</code>
</details>

---

## Architecture at a glance

The script has no state on disk; everything is rebuilt by `scan()` from the
filesystem each time the main menu reappears:

```
main_menu ──► scan() ──► rebuild FILES / GNAMES / GVERS / GROUP_MEMS / G_KEYS / G_FILEIDS
    │
    ├── app list  (one entry per parsed app name)
    └── version_menu (per app) ──► action_menu (per file) ──► run / info / rename / ±x / delete
```

Data structures (all indexed arrays except `GROUP_MEMS`):

| Structure     | Semantics                                        |
|---------------|--------------------------------------------------|
| `FILES[id]`   | absolute path of file #id                        |
| `GNAMES[id]`   | parsed app name for file #id                     |
| `GVERS[id]`   | parsed version (`(unknown)` if unparseable)      |
| `GROUP_MEMS`  | **associative**: app name → member rows (`ver⇥path⇥base`) |
| `G_KEYS[gi]`  | sorted app names (the menu tags)                 |
| `G_FILEIDS[gi]` | space-separated file ids belonging to group #gi |

`id`s are assigned globally in group order during `scan()`, so any reference
from a menu tag resolves through the same arrays everywhere.

## Design decisions

- **Why whiptail/dialog and not pure-bash drawing?** Zero terminal-handling
  code, accessible widgets, and it degrades to `dialog` where `newt` isn't
  available. The cost is a subprocess per menu call and the awkward
  `3>&1 1>&2 2>&3` fd dance to capture the chosen tag on stdout.
- **Why rescan on every main-menu visit?** Deletions, renames, and external
  changes are picked up automatically, and no cache can go stale. The scan is
  cheap at the scale a personal AppImage folder operates at.
- **Launch via `appimage-run` only.** On NixOS AppImages are run with
  `appimage-run` prepended; the file itself is never executed directly, so the
  executable bit is optional hardening, not a requirement.
- **Version sorting** uses `sort -V` (reverse) so newest comes first;
  `(unknown)` sinks below real versions only by luck of collation — acceptable
  for a heuristic layer.
- **Detached runs** use `nohup … </dev/null >/dev/null 2>&1 &` + `disown`, and
  discard output deliberately: a GUI app left attached would hold the terminal
  hostage and pollute it with warnings. Debug with the foreground option.

## Known limitations

- Version parsing is filename-heuristic; apps that don't ship a recognizable
  trailing version token all collapse into `v(unknown)`.
- Renaming rewrites `FILES[id]` in place but does not re-parse; the version
  label in the open menu keeps the old value until the next rescan.
- Background launch reports the PID but discards stderr/stdout, so silent
  failures require a foreground re-run to diagnose.
- No trash/recycle on delete — `rm -f` is final. A "move to .trash/"
  alternative was considered and rejected for scope.

## The debugging trail (kept deliberately)

These are the regressions found during development, in the order they surfaced.
Each one is a classic bash trap worth remembering when touching this script.

### 1. Bareword strings in arithmetic context

```bash
(( RC != 0 || choice == QUIT ))   # WRONG: QUIT is read as a variable
```

Inside `(( ))`, `QUIT` is a *variable reference*, not a string — and under
`set -u` it killed the script on every main-menu iteration (`unbound
variable`), making the menu unnavigable. String comparisons belong in
`[[ ]]`:

```bash
[[ $RC != 0 || $choice == QUIT ]]
```

### 2. `"$array"` expands only the first element (ShellCheck SC2128)

`"$WT"` (an array holding `whiptail --backtitle …`) passed only `whiptail`,
silently dropping `--backtitle` on every single dialog call. Always
`"${WT[@]}"`. Symptom: the backtitle bar was mysteriously absent while
everything else appeared to work.

### 3. Associative-array keys are literal unless you expand a variable

The nastiest one. "Fixing" ShellCheck's SC2004 (`$` unnecessary in arithmetic
context) led to rewriting associative subscripts without `$`:

```bash
GROUP_MEMS[name]+=…   # WRONG: literal key "name", not the app name
```

In *indexed* arrays the subscript is an arithmetic expression and dropping
`$` is correct (`FILES[id]`). In *associative* arrays the subscript is a
**literal string**; `GROUP_MEMS[g]` looks up a key literally spelled `g`.
Result: every AppImage filed under one bogus group named `name`, the trace
showing `GROUP_MEMS[g]: unbound variable`, and a menu showing
`0 file(s) · 1 app(s)`.

Rule to keep: `FILES[id]` for indexed, `GROUP_MEMS["$name"]` for associative.
`$name` does not trigger SC2004, so there is no lint pressure to get this wrong.

### 4. `local a=$1 b=$a` — assignments within one `local` see the old value

SC2318 caught this: `local gid=$1 g=${G_KEYS[gid]}` evaluates `gid` before its
own assignment takes effect, so the group lookup silently used whatever `gid`
leaked in from the caller's scope. Split into two `local` statements.

### 5. Word count vs. first word

`read -r count _ <<<"${G_FILEIDS[gi]}"` was written where the group's file-id
*count* was intended — it yields the **first id**, not the count. The menu then
displayed the app's lowest file id as the version count (`(0 versions)` /
`(1 version)` coincidentally). Counting words in a whitespace-separated list:

```bash
read -ra ids <<<"${G_FILEIDS[gi]}"; count=${#ids[@]}
```

### Testing tips

- `bash -x ./appmgr` dumps every expansion; it caught the associative-key bug
  immediately (`GROUP_MEMS[g]: unbound variable` plus both files appending to
  key `name`).
- `shellcheck` catches 1, 2, and 4 mechanically — but its SC2004 suggestion
  directly caused bug 3. Lint hints are per-construct; apply them with the
  array type in mind.
- When a menu value *looks* plausible, verify it against ground truth anyway
  (bug 5 rendered one app's count correctly by coincidence).

  ---

  > Code generated and revised with the help of Lumo 2.0 Max. Tested on NixOS 26.11.
