<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-sweeping.png" width="110" align="right" alt="">

# Troubleshooting

**The page won't load** — is the black window running `serve.py` still open?
That program is the brain. Closing it stops the page; nothing is lost.

**`Open Brain.bat` flashes and vanishes, or says Python isn't installed** —
install Python from [python.org](https://www.python.org/downloads/) and tick
**"Add python.exe to PATH"** in the installer. If Python is already there,
re-run the installer, choose Modify, and tick it.

**Buttons say the page can't write** — you opened `index.html` as a file.
Start it with the launcher instead, so it's served from `127.0.0.1`.

**A workstream isn't showing up** — its `Status:` is probably a word the
system doesn't know. Stick to `Moving`, `Stalled`, `Blocked`, `Waiting`,
`Not started`, `Done`, `Dropped`, `Parked`.

**A tickbox refuses to tick** — two checklist items in the same file have
identical wording. The page finds a line by a hash of its text, so twins make
it refuse rather than guess. Reword one.

**Port already in use** — set `BRAIN_PORT`:

```
BRAIN_PORT=7799 python3 brain/tools/serve.py     # Mac / Linux
set BRAIN_PORT=7799                              # Windows
```

**Paths in `config.json` on Windows** — forward slashes or doubled
backslashes. `"C:/Users/you/projects/thing"` works, `"C:\\Users\\you\\..."`
works, single backslashes break JSON.

**The page shows old content** — the generated pages are rebuilt from the
markdown. Ask Claude to rebuild, or run:

```
python3 brain/tools/build.py
python3 brain/tools/map.py
python3 brain/tools/rooms.py
```

**A date in a task is being ignored** — a date written only in words inside
the task text ("the trip 20–25 Aug") is invisible to the ranking. Give it a
`(due …)` suffix. Today lists the rest under *what the ranking can't see*.

---

Anything else: open Claude Code in the folder and describe it. `CLAUDE.md`
in there explains how the whole thing fits together, so it can usually
diagnose its own plumbing.
