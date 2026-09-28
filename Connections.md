# Connections

## Start here

| | |
|---|---|
| [Home](Home) | Start of the wiki. |
| [Installing](Installing) | Python, Claude Code, and the double-click that starts it. |
| [The page](The-page) | The five places, the box and For you, with screenshots. |
| [Talking to it](Talking-to-it) | Speak to the brain and hear it answer. |
| [Commands](Commands) | `/onboard`, `/today`, `/brief`, `/wrap` and the rest. |
| [How it works](How-it-works) | The files, the fields, and what makes something go red. |
| [The seven looks](The-seven-looks) | Same brain, seven skins. |
| **Connections** | Chats, calendar, Telegram, email, voice memos, the night shift. |
| [Privacy and boundaries](Privacy-and-boundaries) | What stays on your machine, and what Claude is never allowed to do. |
| [Troubleshooting](Troubleshooting) | When the page will not load or a workstream will not show. |

Each of these is optional and takes minutes. Under the hood, behind the gear at the top right, the page lists them with their live status. Ask Claude in the folder to set any of them up.

## Chats, without logging anything

Bridge your networks inside the free [Beeper Desktop](https://www.beeper.com) app once, covering WhatsApp, Instagram, Telegram and SMS, then keep it open.

Each morning the brain reads chat names and last-activity dates. It never reads message text. Your "last spoke" dates stay true without you logging anything, and the People tab flags who has quietly drifted.

## A Telegram bot, so you can text your brain

Two minutes. Message @BotFather, run `/newbot`, give the brain the token, and pair with the code it shows.

From then on a thought from the bus lands in your inbox, `plan` answers with today's list, and a voice note is transcribed on your machine and turned into tasks. Ask it something in a voice note and the answer comes back as a message and a voice note of its own: see [Talking to it](Talking-to-it).

## Your calendar in the plan

The morning plan can fit itself around your real day. On a Mac, granting Calendar access is enough. On any operating system, subscribe to your calendar's private feed:

```
python3 brain/tools/calendar_read.py --add-feed <address>
```

Google Calendar calls it the "Secret address in iCal format", and Outlook.com has "publish calendar". Then set `"calendar": true` in `brain/config.json`.

It reads titles and times only, on your machine. The address is a key, so it lives in a git-ignored file.

## Email you approve, one message at a time

Claude writes the draft. The page shows exactly what would be sent, meaning the from, to, subject and body. You press the button.

An app password from your provider lives in your system keychain rather than in a file. Personal-circle contacts are blocked in code, so the brain will not message your family whatever a draft says.

**Microsoft accounts can send but not be read.** Microsoft switched off password logins for reading mail, so no app password works for an Outlook, work or school account — there is no setting that changes this. Reading needs Gmail, Yahoo or iCloud. If your tasks arrive at a school Microsoft address, set a rule in Outlook forwarding the senders that matter to one of those, and read them there.

There is also a headers-only read mode, off by default, that answers one question: who has written to you more recently than you wrote back. It never reads a subject or a body, and it only runs when you press the button.

## Tasks from your mail

Whitelist a sender on the page — an address or a whole domain, like your school's — and their emails can propose tasks. The safety is in what the reader is allowed to do, not just who is on the list: only messages your own mail server vouches for (DMARC) are read, the body goes to a small model with no tools and no access to your files, and all it can produce is up to three suggestions in For you, on Today. Nothing enters your brain until you press Accept, which adds one line to your inbox for normal triage. Runs on your click only; the scheduled jobs cannot start it.

## Voice memos

Recordings get transcribed on your own machine, from the Transcribe button beside each one under the hood. A Mac with `mlx_whisper` uses its own GPU, and every other machine needs one install:

```
pip install faster-whisper
```

Set `BRAIN_WHISPER_MODEL` to `medium` or `large-v3` if your machine can carry it. The default is `small`. Audio stays on the machine either way.

## Mornings that run themselves

The brain can write your plan before you are up, and notify you only if something is genuinely on fire.

On Windows, double-click `Set Up Mornings (Windows).bat` once, which registers a 7:00 task that runs on wake if the PC is asleep. On a Mac, `zsh brain/tools/setup_morning.sh` registers the same job as a launchd agent, and `--off` undoes it.

## The night shift

Heavy jobs, meaning queued asks and the end-of-day tidy, run at 01:00 in their own usage window so they never eat your daytime allowance. Set it up once with `Set Up Night Shift (Windows).bat` or `zsh brain/tools/setup_night.sh`, and after that it is a switch under the hood.

On Linux, both scheduled jobs run under plain bash — point cron at `morning.sh` and `night.sh`, or let the [Docker](Docker) stack's cron container do it.

## Your phone

Run [Tailscale](https://tailscale.com) and the page becomes reachable from your phone on your own private network. Nothing is exposed to the internet.

To have it as an app rather than a browser tab, run this once on the machine that hosts the brain:

```
tailscale serve --bg 7718
```

That gives the page a real https address on your tailnet. Open it on the phone, then Share → "Add to Home Screen" on iOS or "Install app" in Chrome on Android. It opens in its own window with its own icon, and the last loaded pages still open when you have no signal.

## Your other repos' Claude

If you use Claude Code inside your own projects, those conversations can know this framework without ever opening the brain's folder:

```
python3 brain/tools/project_prompt.py ~/path/to/repo
```

It prints a short briefing to paste into that repo's `CLAUDE.md`. Add `--hook` and it prints the one-time install that pushes the project's room notes into every prompt there automatically.

## What is different on Windows

Everything above works the same, with two notes. Secrets, meaning the Beeper token and email app passwords, go in Windows Credential Manager, which needs `pip install keyring`. And Tailscale is found automatically, either on PATH or in the default install folder.

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · [Talking to it](Talking-to-it) · [Commands](Commands) · [How it works](How-it-works) · [The seven looks](The-seven-looks) · Connections · [Privacy and boundaries](Privacy-and-boundaries) · [Troubleshooting](Troubleshooting)

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-envelope.png" width="110" align="right" alt="">
