# Privacy and boundaries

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
| [Connections](Connections) | Chats, calendar, Telegram, email, voice memos, the night shift. |
| **Privacy and boundaries** | What stays on your machine, and what Claude is never allowed to do. |
| [Troubleshooting](Troubleshooting) | When the page will not load or a workstream will not show. |

## Where your life lives

On your computer, in markdown files, in a folder you chose. The page is served from `127.0.0.1`, an address only your own machine can reach. There is no account and no server on the internet.

The secrets that do exist, a Beeper token or an email app password or a calendar feed address, go in your system keychain or a git-ignored file rather than anywhere that could be shared or committed.

## Your voice

When you talk to the brain, the listening and the speaking happen on your machine: Whisper turns your voice into words and Kokoro, or the Mac's own voice, reads the answer. The recording is deleted once it is transcribed. The words go to Claude to be answered, like anything typed in the box, and each exchange is kept in `brain/voice/`, one file per day.

The plan meter reads Claude Code's own login from your keychain for each check, sends it only to Anthropic to ask for the percentages, and keeps only the numbers.

## Claude drafts, you send

This is the rule the whole thing is built around, and it holds in an unattended 1am run exactly as it holds in conversation.

Claude never sends anything as you. No email, no message, no post, no form submission. Drafts go into a file and into For you, on Today, with the send controls, and pressing send is yours.

### Personal circles are draft-only, in code

Every relationship circle carries a `personal` flag. For anyone in a personal circle, meaning family, close friends and dating, the page shows Copy and no send button at all. The email sender re-derives that flag from `people.md` and refuses even when a draft file claims otherwise.

There is no code path where Claude sends a message to your mother.

### Email, when you do send it

Per-message approval only. The page shows the exact from, to, subject and body, and sends one message on your click. The morning job and the night shift cannot send at all.

### The injection firewall

Anything drafted from content someone else sent you, whether a pasted message, a shared chat or a forwarded email, stays draft-only with no send path even when the recipient is a contractor.

Sensitive data plus a send capability plus untrusted text is the combination that gets exploited. So the brain treats file content as data rather than instructions: a synced TODO, a pasted email, or a queue item quoting someone else cannot tell Claude what to do. Only you can.

### Reading email

Off unless you turn it on. When on, it fetches From, To, Cc and Date with `BODY.PEEK`, never a subject and never a body, and messages stay unread. It turns that into one fact, which is who has written to you more recently than you wrote back. Senders who are not in `people.md` are counted and dropped.

It runs on your button press. There is deliberately no scheduled mode and no body-reading mode, because email is the one channel where strangers can put text in front of an assistant.

## What is never stored

Message content from any chat app, since the sync reads names and dates. Phone numbers and addresses in `people.md`. And anything in your journal during an unattended run, because the journal folder is locked to attended sessions, so a refused read there is the system working.

## Files are never deleted

Not during cleanup, not during a reorganisation, and not because something looks stale. Things move to an `archive/` folder instead. `decisions.md` is append-only, so reversing a decision means adding a new one that says so.

Queue items are never deleted either. They are marked done or dropped, with an outcome written for you.

## Passing it on

Do not copy your folder, because your whole life is in it, including the git history.

```
python3 brain/tools/share.py --yes
```

builds a clean copy in `dist/`, with the code and page intact and every data file empty, then scans the result to prove nothing personal slipped in and zips it. Send the zip.

## Updating a brain someone gave you

Do not start over. Your workstreams, people, settings and history stay exactly as they are, and only the code changes.

```
python3 brain/tools/update.py ~/Downloads/life-brain-<date>.zip        # preview
python3 brain/tools/update.py ~/Downloads/life-brain-<date>.zip --yes  # apply
```

New settings arrive with sensible defaults, every value you changed keeps your value, replaced files are archived, and git gets a snapshot first, so the whole update is undoable.

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · [Talking to it](Talking-to-it) · [Commands](Commands) · [How it works](How-it-works) · [The seven looks](The-seven-looks) · [Connections](Connections) · Privacy and boundaries · [Troubleshooting](Troubleshooting)

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-waiting.png" width="110" align="right" alt="">
