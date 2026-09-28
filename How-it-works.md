# How it works

## Start here

| | |
|---|---|
| [Home](Home) | Start of the wiki. |
| [Installing](Installing) | Python, Claude Code, and the double-click that starts it. |
| [The page](The-page) | The five places, the box and For you, with screenshots. |
| [Talking to it](Talking-to-it) | Speak to the brain and hear it answer. |
| [Commands](Commands) | `/onboard`, `/today`, `/brief`, `/wrap` and the rest. |
| **How it works** | The files, the fields, and what makes something go red. |
| [The seven looks](The-seven-looks) | Same brain, seven skins. |
| [Connections](Connections) | Chats, calendar, Telegram, email, voice memos, the night shift. |
| [Privacy and boundaries](Privacy-and-boundaries) | What stays on your machine, and what Claude is never allowed to do. |
| [Troubleshooting](Troubleshooting) | When the page will not load or a workstream will not show. |

## The part that sounds impossible

You may have been told a browser page cannot touch your computer, which makes a sync button impossible. That is true for a page you double-click open, the `file://` kind, because browsers wall that off deliberately.

So you do not open the page as a file. `serve.py` is a small web server, Python standard library only, that you start yourself. It serves the page at `127.0.0.1`, an address only your own machine can reach. The buttons send requests to that program, and since you started it, it is allowed to do what you are allowed to do: read your project folders, rewrite a checkbox, rebuild the page, start Claude Code.

The browser never touches your computer. Your own program does, and the page is its remote control. Nothing runs once you close that window.

## The files

| | |
|---|---|
| `brain/workstreams.md` | The whole system. Every other view is a view of this. |
| `brain/next.md` | The three to five things worth your next free hour. |
| `brain/people.md` | The relationships you decided to keep warm, and whether they are. |
| `brain/habits.md`, `goals.md`, `season.md` | What you are building in yourself, your finish lines, this season's bucket list. |
| `brain/waiting.md` | Small "waiting on someone" items that do not merit a workstream. |
| `brain/inbox.md` | Dump one-liners here, or tell the box "Just save it". Claude sorts them. |
| `brain/decisions.md` | Choices you have made, append-only, so you stop re-deciding them. |
| `brain/ideas.md` | The idea shelf. New ventures land here rather than in your workstreams. |
| `brain/config.json` | Decay thresholds, your project folders, your projects and the area of life each belongs to, the settings. |
| `brain/index.html`, `map.html`, `rooms.html`, `synced.md` | Generated. Never edit these; edit the markdown and they rebuild. |

Because it is all markdown, nothing is locked in. It opens in Obsidian, greps fine, diffs fine, and if you abandon the tooling entirely the files still read as plain English.

## A workstream

One `##` heading and a few fields:

```markdown
## Kestrel rebrand

- **Status:** Moving
- **Ball:** Me
- **Area:** Studio
- **Due:** 2026-09-18
- **Touched:** 2026-08-28
- **Since:** 2026-08-28
- **Next:** Put the three logo routes into the deck for Thursday's call
- **Why:** The biggest invoice of the autumn.

- [ ] Three logo routes into the deck (due 2026-09-03) ~3h
- [ ] Ask Hannah for the old brand files (due 2026-09-02) ~10m
```

`Status` uses a fixed vocabulary: Moving, Stalled, Blocked, Waiting, Not started, Done, Dropped, Parked. Invent a new word and the workstream goes invisible in the counts.

`Ball` records whose court it is in, written as Me, Nobody, or "Them" followed by who exactly. `Since` is when it last changed hands, and that is what powers the chase reminders.

`Touched` is the last day you did anything on it, which is the decay clock.

### Task suffixes

| | |
|---|---|
| `(due 2026-09-03)` | When the thing happens or is owed. Takes a range or words too, like `mid-September` or `end of October`. |
| `(by 2026-09-12)` | The last day acting still works, when that is earlier than the deadline. |
| `(urgent)` | Your own word for it, worth about "in the next two days". |
| `(waiting until 2026-09-04)` | Parks it until then. |
| `~90m`, `~2h` | A rough size. A deadline plus a size is what powers the week forecast. |

## What makes something go red

Overdue means past its `Due` date. Cold means it is yours and `Touched` is more than a fortnight ago. Needs a chase means the ball is with someone else and `Since` is more than a week ago. Never started means the status says so and nothing has moved.

A person works the same way, surfacing once they are past the rhythm you chose. So does a goal past its date, which makes its whole project shout.

Thresholds live in `brain/config.json` and are yours to change.

## People

```markdown
## Priya Raman

- **Circle:** Friends
- **Every:** monthly
- **Ball:** Me
- **Last:** 2026-06-12
- **Focus:** yes
- **Pronouns:** she/her
- **Where:** London
- **Reach:** WhatsApp
- **Why:** One of the few people who asks about the work and means it.
```

`Circle` is what the relationship is. The groups live in `config.json` and are yours to define. `Every` is how often, set independently, which is the fix for "family I speak to weekly" against "family I speak to quarterly".

`Reach` is how you prefer to contact this person, and drafts honour it, so someone with `Reach: email` gets an email draft rather than a message. `Register` is how to sound with them: language, formality, whether they text in lowercase.

`Focus: yes` is what you want the relationship to become, and it shortens the quiet fuse so they surface sooner. An acquaintance you would like as a friend stays an acquaintance with focus on. Inflating the circle to express a hope only makes the file lie.

Message content, phone numbers and addresses are never stored here.

## The blueprints

The brain can draw itself. `python3 brain/tools/blueprints.py --export` makes four working drawings from your own files: how a request travels, the skill backbone, where everything lives, and a day of what runs on its own. They land in `brain/blueprints/` as a page, a PDF and a picture per sheet, and the gear links to them. Numbers and times come from your brain, so a rerun keeps them true. These are the demo brain's.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/blueprint-1.png" width="900" alt="Sheet 1, a request end to end: five front doors, one server, three levels from no model to a full Claude run in a sandbox, and drafts that wait for your click.">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/blueprint-2.png" width="900" alt="Sheet 2, the skill backbone: for each area a chore done by hand, the command that replaced it, and what starts it now.">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/blueprint-3.png" width="900" alt="Sheet 3, where it all lives: what comes in, the core Claude keeps organised, what goes out, and the map Claude reads.">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/blueprint-4.png" width="900" alt="Sheet 4, a day on its own: the night shift, the morning plan, recordings and the evening update on a 24-hour line.">
</p>

[What Claude is and is not allowed to do](Privacy-and-boundaries)

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · [Talking to it](Talking-to-it) · [Commands](Commands) · How it works · [The seven looks](The-seven-looks) · [Connections](Connections) · [Privacy and boundaries](Privacy-and-boundaries) · [Troubleshooting](Troubleshooting)

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-sleuthing.png" width="110" align="right" alt="">
