# Troubleshooting

## Start here

| | |
|---|---|
| [Home](Home) | Start of the wiki. |
| [Installing](Installing) | Python, Claude Code, and the double-click that starts it. |
| [The page](The-page) | A tab-by-tab tour, with screenshots. |
| [Commands](Commands) | `/onboard`, `/today`, `/brief`, `/wrap` and the rest. |
| [How it works](How-it-works) | The files, the fields, and what makes something go red. |
| [The six looks](The-six-looks) | Same brain, six skins. |
| [Connections](Connections) | Chats, calendar, Telegram, email, voice memos, the night shift. |
| [Privacy and boundaries](Privacy-and-boundaries) | What stays on your machine, and what Claude is never allowed to do. |
| **Troubleshooting** | When the page will not load or a workstream will not show. |

**The page will not load.** Check whether the black window running `serve.py` is still open. That program is the brain, and closing it stops the page without losing anything.

**`Open Brain.bat` flashes and vanishes, or says Python is not installed.** Install Python from [python.org](https://www.python.org/downloads/) and tick "Add python.exe to PATH" in the installer. If Python is already there, run the installer again, choose Modify, and tick it.

**Buttons say the page cannot write.** You opened `index.html` as a file. Start it with the launcher instead, so it is served from `127.0.0.1`.

**A workstream is not showing up.** Its `Status:` is probably a word the system does not know. Stick to Moving, Stalled, Blocked, Waiting, Not started, Done, Dropped, Parked.

**A tickbox refuses to tick.** Two checklist items in the same file have identical wording. The page finds a line by a hash of its text, so twins make it refuse rather than guess. Reword one of them.

**Port already in use.** Set `BRAIN_PORT`:

```
BRAIN_PORT=7799 python3 brain/tools/serve.py     # Mac / Linux
set BRAIN_PORT=7799                              # Windows
```

**Paths in `config.json` on Windows.** Use forward slashes or doubled backslashes. `"C:/Users/you/projects/thing"` works and `"C:\\Users\\you\\projects\\thing"` works, while single backslashes break JSON.

**The page shows old content.** The generated pages are rebuilt from the markdown. Ask Claude to rebuild, or run:

```
python3 brain/tools/build.py
python3 brain/tools/map.py
python3 brain/tools/rooms.py
```

**A date in a task is being ignored.** A date written only in words inside the task text, like "the trip 20-25 Aug", is invisible to the ranking. Give it a `(due ...)` suffix. Today lists the rest under what the ranking cannot see.

For anything else, open Claude Code in the folder and describe it. `CLAUDE.md` in there explains how the whole thing fits together, so it can usually diagnose its own plumbing.

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · [Commands](Commands) · [How it works](How-it-works) · [The six looks](The-six-looks) · [Connections](Connections) · [Privacy and boundaries](Privacy-and-boundaries) · Troubleshooting

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-sweeping.png" width="110" align="right" alt="">
