<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-sleuthing.png" width="110" align="right" alt="">

# How it works

## The part that sounds impossible

You may have been told a browser page can't touch your computer, so a sync
button is impossible. That's true for a page you double-click open
(`file://…`) — browsers wall that off deliberately.

So you don't open the page as a file. `serve.py` is a small web server —
Python standard library only — that **you** start, and it serves the page at
`127.0.0.1`, an address only your own machine can reach. The buttons send
requests to that program, and since you started it, it's allowed to do what
you're allowed to do: read your project folders, rewrite a checkbox, rebuild
the page, start Claude Code.

The browser never touches your computer. Your own program does, and the page
is its remote control. Nothing runs when you close that window.

---

## The files

| | |
|---|---|
| `brain/workstreams.md` | **The whole system.** Every other view is a view of this. |
| `brain/next.md` | The three to five things worth your next free hour. |
| `brain/people.md` | The relationships you decided to keep warm, and whether they are. |
| `brain/habits.md` · `goals.md` · `season.md` | What you're building in yourself, your finish lines, this season's bucket list. |
| `brain/waiting.md` | Small "waiting on someone" items that don't merit a workstream. |
| `brain/inbox.md` | Dump one-liners here, or use the Capture button. Claude sorts them. |
| `brain/decisions.md` | Choices you've made, append-only, so you stop re-deciding them. |
| `brain/ideas.md` | The idea shelf. New ventures land here, not in your workstreams. |
| `brain/config.json` | Decay thresholds, your project folders, the settings. |
| `brain/index.html` · `map.html` · `synced.md` | **Generated. Never edit these** — edit the markdown, they rebuild. |

It's all markdown, so nothing is locked in. It opens in Obsidian, greps fine,
diffs fine, and if you abandon the tooling entirely the files still read as
plain English.

---

## A workstream

One `##` heading and a few fields:

```markdown
## Kestrel — rebrand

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

**Status** is a fixed vocabulary: `Moving`, `Stalled`, `Blocked`, `Waiting`,
`Not started`, `Done`, `Dropped`, `Parked`. Invent a new word and the
workstream goes invisible in the counts.

**Ball** is whose court it's in — `Me`, `Them — who exactly`, or `Nobody`.
**Since** is when it last changed hands, and it's what powers the chase
reminders.

**Touched** is the last day *you* did anything on it. That's the decay clock.

### Task suffixes

| | |
|---|---|
| `(due 2026-09-03)` | When the thing happens or is owed. Takes a range or words too — `mid-September`, `end of October`. |
| `(by 2026-09-12)` | The last day *acting* still works, when that's earlier than the deadline. |
| `(urgent)` | Your own word for it. Worth about "in the next two days". |
| `(waiting until 2026-09-04)` | Parks it until then. |
| `~90m` · `~2h` | A rough size. Deadline plus size is what powers the week forecast. |

---

## What makes something go red

- **Overdue** — past its `Due` date.
- **Cold** — yours, and `Touched` is more than a fortnight ago.
- **Needs a chase** — the ball is with someone else and `Since` is more than a week ago.
- **Never started** — status `Not started` and nothing has moved.

A person works the same way: past the rhythm you chose for them, they
surface. So does a goal past its date, which makes its whole room shout.

Thresholds live in `brain/config.json` and are yours to change.

---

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

**Circle** is what the relationship *is* — the groups live in `config.json`
and are yours to define. **Every** is how often, set independently, which is
the fix for "family I speak to weekly" versus "family I speak to quarterly".

**Reach** is how you prefer to contact this person, and drafts honour it — a
`Reach: email` person gets an email draft, not a message. **Register** is how
to sound with them: language, formality, whether they text in lowercase.

**Focus: yes** is what you want the relationship to *become*, and it shortens
the quiet fuse so they surface sooner. An acquaintance you'd like as a friend
stays an acquaintance with focus on — never inflate the circle to express a
hope.

Message content, phone numbers and addresses are never stored here.

**[→ What Claude is and isn't allowed to do](Privacy-and-boundaries)**
