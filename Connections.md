<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-envelope.png" width="110" align="right" alt="">

# Connections

Each of these is optional and takes minutes. The **Connections** button at
the top right of the page shows the same list with live status. Ask Claude in
the folder to set any of them up.

---

## Chats, without logging anything

Bridge your networks — WhatsApp, Instagram, Telegram, SMS — inside the free
[Beeper Desktop](https://www.beeper.com) app once, and keep it open.

Each morning the brain reads chat **names and last-activity dates**. Never
message text. Your "last spoke" dates then stay true without you logging
anything, and the People tab flags who has quietly drifted.

## A Telegram bot — text your brain from anywhere

Two minutes: message @BotFather, `/newbot`, give the brain the token, pair
with the code it shows.

From then on a thought from the bus lands in your inbox, `plan` answers with
today's list, and a voice note is transcribed on your machine and turned into
tasks.

## Your calendar in the plan

The morning plan can fit itself around your real day. On a Mac, granting
Calendar access is enough. On any OS, subscribe to your calendar's private
feed:

```
python3 brain/tools/calendar_read.py --add-feed <address>
```

Google Calendar calls it "Secret address in iCal format"; Outlook.com has
"publish calendar". Then set `"calendar": true` in `brain/config.json`.

Titles and times only, fetched and read on your machine. The address is a
key, so it lives in a git-ignored file.

## Email you approve, one message at a time

Claude writes the draft. The page shows exactly what would be sent — from,
to, subject, body. You press the button.

An app password from your provider lives in your system keychain, never in a
file. Personal-circle contacts are blocked in code: the brain will not
message your family, whatever a draft says.

There's also a headers-only read mode, off by default, that answers exactly
one question — who has written to you more recently than you wrote back. It
never reads a subject or a body, and only runs when you press the button.

## Voice memos

Recordings dropped on the page get transcribed locally. A Mac with
`mlx_whisper` uses its own GPU; every other machine needs one install:

```
pip install faster-whisper
```

Set `BRAIN_WHISPER_MODEL` to `medium` or `large-v3` if your machine can carry
it — the default is `small`. Audio never leaves the machine.

## Mornings that run themselves

The brain can write your plan before you're up, and notify you only if
something is genuinely on fire.

- **Windows** — double-click `Set Up Mornings (Windows).bat` once. Registers a 7:00 task; if the PC is asleep it runs on wake.
- **Mac** — `zsh brain/tools/setup_morning.sh` registers the same job as a launchd agent. Undo with `--off`.

## The night shift

Heavy jobs — queued asks, the end-of-day tidy — run at 01:00 in their own
usage window, so they never eat your daytime allowance. Set it up once
(`Set Up Night Shift (Windows).bat`, or `zsh brain/tools/setup_night.sh` on a
Mac), then it's a switch on the page.

## Your phone

Run [Tailscale](https://tailscale.com) and the page is reachable from your
phone on your own private network. Nothing is exposed to the internet.

## Your other repos' Claude

If you use Claude Code inside your own projects, those conversations can know
this framework without ever opening the brain's folder:

```
python3 brain/tools/project_prompt.py ~/path/to/repo
```

It prints a short briefing to paste into that repo's `CLAUDE.md`. Add
`--hook` and it prints the one-time install that pushes the project's room
notes into every prompt there automatically.

---

## What's different on Windows

Everything above works the same. Two notes:

- Secrets (the Beeper token, email app passwords) go in Windows Credential Manager, which needs `pip install keyring`.
- Tailscale is found automatically, on PATH or in the default install folder.
