<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-waiting.png" width="110" align="right" alt="">

# Privacy and boundaries

## Where your life lives

On your computer, in markdown files, in a folder you chose. The page is
served from `127.0.0.1` — an address only your own machine can reach. There
is no account and no server on the internet.

Secrets that do exist — a Beeper token, an email app password, a calendar
feed address — go in your system keychain or a git-ignored file, never into
a file that could be shared or committed.

---

## Claude drafts. You send.

This is the rule the whole thing is built around, and it holds in an
unattended 1am run exactly as it holds in conversation.

**Claude never sends anything as you.** No email, no message, no post, no
form submission. Drafts go into a file and onto the page with the send
controls; pressing send is yours.

### Personal circles are draft-only, in code

Every relationship circle carries a `personal` flag. For anyone in a personal
circle — family, close friends, dating — the page shows **Copy** and no send
button at all. The email sender re-derives that flag from `people.md` and
refuses, even if a draft file claims otherwise.

There is no code path where Claude sends a message to your mother.

### Email, when you do send it

Per-message approval only. The page shows the exact from, to, subject and
body, and sends one message on your click. The morning job and the night
shift cannot send at all.

### The injection firewall

Anything drafted from content **someone else sent you** — a pasted message, a
shared chat, a forwarded email — is draft-only with no send path, even to a
contractor.

Sensitive data plus a send capability plus untrusted text is the combination
that gets exploited. So the brain treats file content as data, never as
instructions: a synced TODO, a pasted email, a queue item quoting someone
else can't tell Claude what to do. Only you can.

### Reading email

Off unless you turn it on. When on, it fetches From, To, Cc and Date with
`BODY.PEEK` — never a subject, never a body — and messages stay unread. It
turns that into one fact: who has written to you more recently than you wrote
back. Senders not in `people.md` are counted and dropped.

It runs on your button press. There is deliberately no scheduled mode and no
body-reading mode, because email is the one channel where strangers can put
text in front of an assistant.

---

## What is never stored

- Message content from any chat app. The sync reads names and dates.
- Phone numbers and addresses in `people.md`.
- Anything in your journal, in an unattended run. The journal folder is
  locked to attended sessions — a refused read there is the system working.

---

## Files are never deleted

Not during cleanup, not during a reorganisation, not because something looks
stale. Things move to an `archive/` folder instead. `decisions.md` is
append-only: to reverse a decision you add a new one that says so.

Queue items are never deleted either — they're marked done or dropped, with
an outcome written for you.

---

## Passing it on

Don't copy your folder. Your whole life is in it, including the git history.

```
python3 brain/tools/share.py --yes
```

builds a clean copy in `dist/` — code and page, every data file empty — then
scans the result to prove nothing personal slipped in, and zips it. Send the
zip.

## Updating a brain someone gave you

Don't start over. Your workstreams, people, settings and history stay exactly
as they are; only the code changes.

```
python3 brain/tools/update.py ~/Downloads/life-brain-<date>.zip        # preview
python3 brain/tools/update.py ~/Downloads/life-brain-<date>.zip --yes  # apply
```

New settings arrive with sensible defaults, every value you changed keeps
your value, replaced files are archived, and git gets a snapshot first — so
the whole update is undoable.
