# Installing

## Start here

| | |
|---|---|
| [Home](Home) | Start of the wiki. |
| **Installing** | Python, Claude Code, and the double-click that starts it. |
| [Docker](Docker) | The brain on a home server — page and night jobs in containers. |
| [The page](The-page) | The five places, the box and For you, with screenshots. |
| [Talking to it](Talking-to-it) | Speak to the brain and hear it answer. |
| [Commands](Commands) | `/onboard`, `/today`, `/brief`, `/wrap` and the rest. |
| [How it works](How-it-works) | The files, the fields, and what makes something go red. |
| [The seven looks](The-seven-looks) | Same brain, seven skins. |
| [Connections](Connections) | Chats, calendar, Telegram, email, voice memos, the night shift. |
| [Privacy and boundaries](Privacy-and-boundaries) | What stays on your machine, and what Claude is never allowed to do. |
| [Troubleshooting](Troubleshooting) | When the page will not load or a workstream will not show. |

About ten minutes, most of it waiting for Python to download.

If you have never used a terminal, open `START HERE (Mac).md` or `START HERE (Windows).md` in the folder instead. Same steps, walked through assuming nothing.

## 1. Get the files

Download the repo as a zip, or clone it:

```
git clone https://github.com/seedlessorange/life-brain-starter.git life-brain
```

Put the folder somewhere permanent. `Documents/life-brain` is fine. Downloads is not, and neither is anywhere a cloud sync client will fight you over it.

## 2. Python 3

Free, from [python.org/downloads](https://www.python.org/downloads/).

On Windows, tick "Add python.exe to PATH" on the first screen of the installer. That one checkbox is the difference between everything working and nothing working. If you already installed Python without ticking it, run the installer again, choose Modify, and tick it there.

Macs and most Linux machines already have Python.

## 3. Start it

On Windows, double-click `Open Brain.bat`. On a Mac, double-click `Open Brain.command`. From any terminal, run `python brain/tools/serve.py`, using `python3` or `py -3` if that is what your machine answers to.

Your browser opens `http://127.0.0.1:7718`. Leave the black window open while you use it, because that little program is what lets the buttons write to your files. Closing it stops the brain and loses nothing, so double-click again when you want it back.

On a Mac, macOS may want to trust the folder the first time. `START HERE (Mac).md` covers that.

## 4. Claude Code

Install [Claude Code](https://claude.com/claude-code). The page works without it, but you lose the half that does the filing.

## 5. Fill the brain

Open a terminal in the folder, run `claude`, then:

```
/onboard
```

You talk about your projects, the people you owe replies to, and the things you keep meaning to do. It builds the brain from what you said, including the workstreams, the people, the habits and the first plan.

If you would rather do it by hand, `brain/workstreams.md` explains its own format at the top of the file. If you have been using Claude for years already, `/import-history` folds an account export's worth of old conversations in.

## 6. Point it at your project folders

Open `brain/config.json` and put your real project folders in `sources`. Any folder with a `TODO.md`, `CLAUDE.md` or `README.md` in it will do.

The page re-reads those folders every twenty minutes, and each project shows up with its open items and how long since anyone worked on it. The dot in the header shows when it last synced, and clicking it syncs now.

If you are not sure what to list, `/discover` scans your machine and proposes the folders worth following.

## Then the habit is two commands

`/brief` when you sit down, `/wrap` when you get up.

The triage, the re-ranking, the dates and the page rebuilds happen without you. A second brain that needs discipline from a busy person is dead in three weeks, so this one does not ask for any.

[Take the tour of the page](The-page)

---

[Home](Home) · Installing · [The page](The-page) · [Talking to it](Talking-to-it) · [Commands](Commands) · [How it works](How-it-works) · [The seven looks](The-seven-looks) · [Connections](Connections) · [Privacy and boundaries](Privacy-and-boundaries) · [Troubleshooting](Troubleshooting)

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-wayfinding.png" width="110" align="right" alt="">
