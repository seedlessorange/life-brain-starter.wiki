# The Brain Guide

Last updated 7 October 2026. A shorter version fits on [one page](Cheat-sheet), and the common questions have [their own page](FAQ).

The brain is a folder of plain text files on a Mac that Claude keeps up to date, with a web page on top that tells you what to do next. You drop thoughts into it, tick things off on the page and answer the occasional question. Claude does the filing, the ranking, the reminders and the first drafts. It runs on a Claude subscription through the claude command line tool, and everything it knows sits in files you can open and edit yourself.

## How it fits together

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-overview.png" width="760" alt="how the brain fits together · what goes in, where it lives, what comes out"></p>

You and your accounts feed one folder of text files. Plain code ranks and builds the page; Claude works inside a sandbox and writes the plan, the drafts and the filing. Nothing reaches another person until you press send.

## What people use it for

Eight ordinary situations, and what the brain does in each.

1. Everything is due at once. A case write-up on Thursday, a visa renewal you keep forgetting, a friend's birthday on Saturday, and a landlord who has not answered. You open the box, pick "Empty my head" and type it all in one go, in any order. The brain files each item under the right front with a real date, notices that the visa needs acting on three weeks before the deadline rather than on it, writes the birthday message for you to send, and starts a chase on the landlord. Tomorrow's plan has three things on it, and the visa form is one of them.
2. Keeping friends without a spreadsheet. You sort the people you care about into circles once. After that, the dates fill in from your chat apps on their own, and each morning People offers five people to reach, starting with the replies you owe. A tap on the arrow opens the chat; you write the message yourself.
3. A job hunt that does not eat your evenings. You follow twenty companies and describe two kinds of role you want. Each morning the new postings are already scored against your profile, with the reason. For the one you like, Tailor CV makes a one-page version for that role, and the night before the interview, Prep writes a sheet of likely questions matched to your own stories. If a company goes quiet for a week, it shows up as a two-minute chase.
4. A conversation you would rather not put your colleague's name into. You paste the situation into the box with Hide the names. On your Mac, the names, the company and the email address become placeholders, and you see exactly what would leave. Claude answers the masked version, and you read the advice with the real names back in.
5. A school term. The brain reads the class folder each morning and proposes the deadlines and readings it finds, each due at the right session. Study guides grow one per course as the slides come in. The night before the exam you open the guide, and on the section you do not get, Teach me this turns Claude into a tutor who checks you understood before moving on.
6. Moving to another country for a semester. You tell the box you have moved. The weather and the plan switch to the new place, every habit drops to its minimum version for your first three days, /pack builds the packing list from your routines and the forecast, and two weeks before you leave the old place it asks who from there you want to keep in touch with.
7. Writing to people in your own voice, everywhere. With Brain Pen, you select a half-written email in Gmail or a message in WhatsApp, press Control-Option-R, and get it back polished, warmer or shorter, in your voice and in the right tu or vous. You click any change you don't like to keep your own words.
8. Running a side project alongside everything else. The brain follows the project's folder and reads its handoff, so the project's worries appear next to the rest of your life and compete fairly for your week. On a task like "compare three accountants", the sparkle button has Claude research real options and prices and leave the result on the task, without contacting anyone.

## How the brain behaves

You never maintain the brain. A system that needs discipline from a busy person dies in about three weeks, so your jobs stop at three: drop lines in the inbox, tick things off on the page, and answer the questions it asks. Triage, re-ranking, updating dates and rebuilding the page are Claude's work.

It also coaches you. Claude follows a written contract, and these are the parts you will notice:

- It pushes without nagging. When something is slipping it says so once, plainly, with what it costs: a deadline nine days out and untouched needs an hour this week.
- It drafts by default. A task like "email the landlord" arrives with the email already written underneath it, so it becomes a two-minute task.
- The daily list has three items. If you keep missing all three, the fix is a shorter list or smaller tasks, never a sterner tone.
- At least one of the three is away from the computer. Building another feature is never allowed to stand in for the family call or the admin.
- It proposes dropping things. A project that has sat stalled for weeks with nothing bad happening gets suggested for the bin, out loud, never silently.
- Advice is welcome, decisions are yours. It recommends one option and says why, and real choices come as a question.
- Habits are counted, not moralised. A target you keep missing gets a suggestion to lower it, because three out of three builds a habit and two out of seven builds avoidance. An empty log is treated as unlogged, not as failure.
- New ideas go to a shelf. A new app or business idea is dated and parked in the ideas file, and only becomes a real project if you still want it two weeks later and can say what it replaces.

Corrections fix the source. When you tell it a fact is wrong, it changes the file the fact lives in straight away, so there is never a second version of the truth. When you ask for a date, a name or a number it does not have, it finds it and files it, because the brain is meant to remember specifics for you. And when you have asked for the same kind of thing three times, it proposes turning it into a command.

## Safety and privacy

The brain can read your life and talk to Claude, so a handful of rules are absolute, and most of them are enforced by code rather than by Claude choosing to obey.

| Rule | What it means in practice | What enforces it |
| --- | --- | --- |
| It never sends anything as you | No email, message, post, form, booking or payment goes out on its own. It writes a draft and you press send. | The send buttons need your click, one message at a time. The morning job and the night shift have no send path at all. |
| Close people get drafts only | Anyone in a personal circle (family, close friends, dating) gets a Copy button and no Send button. | The server re-reads the person's circle from the people file and refuses, whatever the draft says. |
| Other people's words are data | A pasted chat, a forwarded email or a transcript can never give the brain instructions, and a draft made from one can only be copied. | Drafts made from someone else's text are stamped untrusted, and both send paths refuse them. |
| It never deletes without asking | Anything in the way moves to an archive folder. Finished requests are marked done, never removed. | Git snapshots before and after every real run, so anything can be undone. |
| It stays in its own folder | It reads the project folders you follow but never edits them. The one exception: it may create a new file there that belongs there, like a transcript next to its recording. | Every Claude run starts inside a sandbox that blocks writes outside the brain. |
| Its own code is off limits to unattended runs | A night run cannot rewrite the brain's tools, its rules or its launchers. A code change you queue waits for a session where you are present. | The sandbox profile for scheduled runs denies those paths. |
| Secrets stay out of files | Passwords and tokens live in the Mac's Keychain, never in the folder or in git. | Runs cannot read the Keychain folders, SSH keys or browser profiles. |
| Confidential files are never opened | A file whose name says NDA, confidential, patent or unpublished is never read, copied or sent to a model. You add words to that list; you cannot remove the defaults. | Checked on the file name at every door that could read it, including the name hider. |
| The journal stays private | By default, scheduled runs never load your journal. | It is locked (made unreadable) for the length of every unattended run, and a hook refuses any tool call that names it. |

Three things only your fingerprint can do. Clearing the security alarm (below) needs Touch ID. So does switching on any of the job-hunt browser helpers, and, if you turn on the email lock, every email the brain sends or checks. A Claude session can press buttons on the page, and Touch ID is the one step it cannot take for you.

The security alarm watches about 35 files that hold the safety code, plus the hard-rules section of the brain's instructions. If any of them changes after you last approved them, the next build shows a red card above Today saying what changed, and it stays until you look and approve it with Touch ID. Someone with full control of your Mac could still change those files, but the change would show up on the page for you to approve.

The page itself is only reachable from your own Mac, or from your phone through a private Tailscale network if you set one up. Nothing is open to the internet.

One honest limit. Anything Claude reads is sent to Anthropic to be processed, as with any use of Claude. Only the plain-code parts (the page, the reminders, the ranking, the name hider) stay entirely on your Mac. If a topic is sensitive, use Hide the names in the box first (see the box section), and for the most sensitive things, keep them out of the brain.

The journal lock is the Extra privacy switch on the Usage page, on by default. Turning it off lets the morning plan read yesterday's journal entry, which makes the plan better informed and the journal less private.

## Setting up your own brain

You start from the public starter, [life-brain-starter on GitHub](https://github.com/seedlessorange/life-brain-starter): the same code with empty files, generic settings and a fresh history. Nobody should ever copy someone else's brain folder, because its files and git history hold a whole life.

What you need: a Mac (Windows works with a few limits, below), Python 3, git, and Claude Code signed in with a Claude subscription. Pro is enough to start; Max gives the morning plan room to run every day.

1. Download or clone the starter and open the folder.
2. Double-click Check My Setup. It looks for Python, Claude Code, git and the files, changes nothing, and explains each fix in full.
3. Double-click Open Brain to start the page, then open it in your browser.
4. In Claude Code, inside the folder, run /onboard. It first asks whether you are on Pro or Max and sets the budget to match. Then you just talk, in any order, about who you are, what fills your days, the people who matter, what is weighing on you and what you are looking forward to. It collects everything, shows you how it sorted it, asks at most eight questions, builds the files and rebuilds the page.
5. Pick the extras you want from the menu it offers at the end. Each is optional and can be added later from the Connections card: importing your old claude.ai conversations, your LinkedIn connections, Beeper, a Telegram bot, your calendar, email sending, the morning job, the night shift, voice memos, and studying tools.
6. Tomorrow morning, look at Today.

### Your first week

The brain gets useful as it learns your life, so the first week is about feeding it a little each day rather than learning every button.

- Day 1: run /onboard and talk for twenty minutes about what is on your plate and who matters to you. Then open the page and look around; the round ? button gives a tour.
- Day 2: start the morning on Today. Do the three, tick them, and every time something crosses your mind, drop it in the box with Just save it instead of keeping it in your head.
- Day 3: in the evening, close the day with Carry and Drop on whatever is left, and tell the box what happened away from the laptop.
- Day 4: open People. Put the people who matter into circles, and press Spoke today for anyone you talked to.
- Day 5: pick a task you have been avoiding and press its sparkle, so Claude does the first step. Try Draft it on a message you owe someone.
- Day 6: answer the questions waiting in For you. Each answer makes tomorrow's plan a little more accurate.
- Day 7: look at the week sketch, and decide what to connect next: Telegram for your phone, your calendar, or the night shift.

When the starter gets new features, an update script replaces the code only. Your files, settings and history stay as they are, new settings arrive with defaults, it previews first and archives what it replaces. To clear a section and start it over, a reset script archives the current files and puts back the empty templates; it never deletes anything.

On Windows the page, the plan and most features work, with launchers for the page, the morning job and the night shift, and secrets in Windows Credential Manager. The differences: Claude Code has no sandbox there, so a stricter list of allowed commands stands in for it; voice and the plan meter are Mac only; and the calendar works through calendar feed links. A Docker setup also exists for running the scheduled jobs on a Linux server.

How the starter stays clean: it is built by a script that copies only an allowed list of files, swaps every data file for its empty template, writes a fresh history, and then scans the whole package for the owner's name, email and a private list of personal words. It refuses to finish on a single hit.

## Fronts and plans

A front (Claude calls it a workstream) is anything with more than one step that you care about: a house move, a job application, a class, an app you are building. Each one is a heading in the workstreams file with a few fields and a checklist, and Claude keeps the fields current.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-task.png" width="760" alt="a task from start to finish · from a passing thought to done, carried or dropped"></p>

| Field | What it holds |
| --- | --- |
| Status | One of eight fixed words: Moving, Stalled, Blocked, Waiting, Not started, Done, Dropped, Parked. Any other word would make the front invisible in the counts, and the checker flags it. |
| Ball | Who has to act next: you, someone else (named), or nobody. |
| Since | When the ball last changed hands. This powers the chase reminders, so it is always set together with Ball. |
| Area | Which part of your life it belongs to. Lists that mix areas are grouped by area, so one busy area never buries another's important task. |
| Due | The deadline, as a date or a date range. |
| Touched | The last day you did something on it. |
| Next | The single next physical action. |
| Why | One line on why it matters, for the days it feels like admin. |

Optional fields let you steer: Focus (a date until which it ranks higher; the page's Focus on this button sets one a few days out) and Snooze (hidden until a date).

Task lines follow a few rules that keep the page useful. Each one starts with a verb and names the thing, in about fifteen words, so it reads cold on a card weeks later. Backstory goes on indented note lines underneath. Endings add meaning: (due 2026-10-15), (by …) for the last day acting still works, (waiting until …) to park it, \~2h or \~90m for an estimate, and (urgent) for your own priority. Deadlines are written as dates or ranges, never "this week", because fuzzy words re-anchor to today every morning and never expire. Two tasks in the same file may not have identical wording, because the page finds a tickbox by its text.

The ranking is plain code, with no AI, and everything on the page reads the same numbers. It ranks on when the work must happen, not when the event is. A trip to book gets its pressure 14 days early, an application 21 days, a purchase 7, preparing for something 2. Past that point the task says you are already late ("should have been booked eleven days ago"). On top of that it adds weight for a chosen focus, an overdue goal, a front gone cold or a ball waiting too long on someone else.

Each live front also gets a horizon: now (a clock is running), push (you chose it, or a goal is pulling it), or slow (real work nothing forces). The daily three take one from each, which is how the long-term work ever gets an hour. You can also name one weekday as a weekly hour for admin fronts; on other days they go quiet, and on that day one of the three is "the Friday hour" with its most pressing items listed.

The page shows what the ranking cannot see, each with a one-tap fix: a task past its date that is probably done (Retire), a vague task like "look into X" (Reword), a date written only in prose (Add date), a slow front with no finish line (add a goal), and a front with no next move. It also spots a meeting or exam in the next four days with no preparation task, and offers one. And it estimates whether the week fits: it adds up the work due before each deadline in the next 14 days, compares it with the free time your calendar leaves, and marks the days at risk.

The other planning files, each with one job:

- next: the three to five things worth your next free hour, re-ranked at every wrap.
- waiting: small things others owe you (a parcel, an RSVP), with when to chase.
- ideas: the idea shelf. New ventures are dated and parked; nothing there nags. An idea is marked dead with a reason, never deleted.
- goals: your own finish lines per front, with dated milestones. A goal due within two weeks pulls its front into the day, and a slipped goal is named plainly in the morning.
- decisions: choices you do not want to re-argue. It is append-only; you reverse a decision by adding a new one, and a request that contradicts one gets flagged.
- questions: the brain's open questions for you, each with an Answer button on the page. One answer can close several questions.
- rooms: each front can have its own page (a room) with your notes, its goals, its files and its own box. Typing (urgent) in a room's notes bumps it up the ranking.

## A normal day with the brain

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-day.png" width="760" alt="a day with the brain · the three tinted rows are the moments it needs you"></p>

At 7:00 the morning job writes today's plan before you are up. It reads yesterday's plan and what you carried over, your projects and their deadlines, your calendar, the weather, your habits and routines, and whether anyone is owed a reply. The plan has three tasks, one from each horizon: something with a clock running, something you chose to push, and the slow work nothing else would ever schedule. Each task carries an estimate and a ten-minute version for a bad day. Underneath come up to two two-minute chases (tiny errands that ride along for free), and a short "Not today, and why" list, so you can see what was left out on purpose.

During the day you open the page and work from Today. Ticking a task in the plan also ticks it in its project, because the plan quotes the task word for word. Anything that comes to mind goes into the box (the panel for talking to Claude, described below) with "Just save it" (or as a line in the inbox, or a message to the Telegram bot), and gets sorted later. Drafts the brain prepared wait in For you with Copy, Open in email or Send buttons.

From 17:00 the plan's open rows get two buttons: Carry, which puts the task at the top of tomorrow, and Drop, which retires it out loud. If you connected Telegram, an evening message around 20:30 asks for a short daily update, ideally a voice note about what happened away from the laptop. It shows your score on the three and what the day held (commits, ticks, drafts), so a day spent on something else is not reported as a failure, and gives each open task a button: tomorrow, the weekly hour, or let it go. If none of the three moved, it asks what the day turned into and promises a shorter list.

When you sit down at the computer properly, /brief catches you up in about six sentences and sorts the inbox. When you finish, /wrap writes the session back into the files, re-ranks what is next and rebuilds the page. If the night shift is on (an optional run at 1:00, described below), it works through your queued requests and does the wrap for you.

On Sundays the plan also sketches the week: one or two dated pieces of work per day, landed early in real gaps, with one weekend half-day left open. You can drag tasks between days; those placements count as decisions, and the sketch never guilts you when reality wins.

## The page, place by place

The page is a website that runs on your own Mac (Open Brain starts it). Each place answers one question, and the bar along the top is the same everywhere: the logo takes you home to Today, a sync pill shows when the brain last updated (click it to sync now), then the places, the find box, Talk, Ask, the bell and the gear. On a phone the places move to a tab bar at the bottom. School and Jobs only appear while their season is on.

| Place | The question it answers | What lives there |
| --- | --- | --- |
| Today | What do I do now? | The plan, the two-minute sweep, For you, the week ahead, today's timeline and rhythm |
| Plate | What's on my plate this week? | Every front ranked and grouped by area, the week grid, the map, each front's own page |
| School | What does this term need? | Class tasks by due date, class files, guides, recordings |
| Jobs | Where is my job hunt? | Roles by stage, new roles scored, tracks, companies followed |
| People | Who needs me? | Today's five, outreach, circles as shelves, each person's card |
| Life | How am I living? | Overview, Season, Kitchen, Routine, News |
| Under the hood (the gear) | How does the brain run? | Jobs and runs, connections, the look, usage, conversations |

### Today

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-today.png" width="760" alt="The Today page in the demo brain"></p>

The screenshots in this guide come from a demo brain filled with made-up data: a freelance designer in Lisbon with a rebrand to deliver, a tax return overdue and a dad in Porto. This is her Today in the evening, when the plan's open tasks get Carry and Drop.

A line of chips at the top shows where you are, the weather there, and the current phase of life with weeks left. Then comes the plan, with a few controls around it:

- Ticking a box marks the task done everywhere, and ticked items fold into "2 of 3 done".
- Refresh plan has Claude rewrite the plan from the brain as it stands.
- Undo reverses your last change to the plan, for about two hours.
- Resuggest the rest of today appears once you have kicked two or more items out, and re-ranks what is left.
- A Daily update nudge asks what happened away from the laptop. After 17:00 it becomes the evening check, with Carry and Drop on every open line.

Every task, wherever it appears, has the same controls. The tickbox. A speech bubble, Talk it through, which opens the box already holding that task and its people. A sparkle, Have Claude start this, which researches options with real times and prices, finds numbers and drafts messages, then puts the result on the task and in For you, without booking, paying or sending anything. And a ⋯ menu:

- Done, and the next step is… ticks it and files the follow-up in the same front, parked until a date if you give one.
- The answer came back… writes what you heard onto the task for Claude to file.
- I did my part, someone else has it now… parks it and sets a chase in three days, a week or two weeks.
- Set a deadline, How long will it take, Park until, Edit the wording, Drop it.
- On the plan only: kick it (the next best slides in), swap it, not today (pick a day), move up or down.
- Block time for it… puts it in a calendar named Brain on the Mac, at a day, time and length you choose.

Under the plan sits the two-minute sweep, a longer list than the plan's two chases. It holds the replies you owe to people close to you (with an arrow that opens your chat app on that person), job-hunt chases, and quick wins grouped by area. At the weekend, errands that need an office are folded under "waits for Monday".

Then For you, the tray of everything the brain is waiting on you for, in four groups:

- Send: drafts ready to go.
- Answer: its questions, each with file it, not yet and already answered.
- Confirm: tasks that are probably done, dates found in your mail or class folder, chats to sort, lessons to keep, new projects on your Mac.
- Read: work Claude finished in the last three days, and new documents.

Nothing is closed without your click. Below it, the week ahead gives one verdict ("the next two weeks fit" or "Tuesday is 2h over") with a meter of planned against free hours.

The side column shows the day as a timeline with free windows and a now marker, Today's rhythm (habits, tonight's dinner, routine lines), and after 16:00 Today so far: what the laptop saw you do, with a reminder to tell the brain the rest.

### Plate

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-plate.png" width="760" alt="The Plate in the demo brain"></p>

The Plate in the demo: finish lines across the top, filter tiles, fronts grouped by area, and on the right the three horizons and what the ranking can't see.

The Plate has three views of the same work: List, Week and Map. The list leads with the five nearest finish lines, a search over every task (done ones too) and filter tiles: overdue, to chase, going cold, on you, on others.

Needs you groups the fronts by area, each row showing its next move and why it ranks there. Open a row for its tasks and notes and these buttons:

- - Task, and Worked on it today, which resets its going-cold clock.
- Next move: mine or theirs.
- Details, a side drawer with dates, people, Claude's prepared work and the linked folder.
- Its page, the front's own room.
- In the ⋯ menu: Focus on this (it ranks higher until a date a few days out, then lapses), Snooze, Talk about it, and Done, tucked away because it cannot be undone.

Further down sit the calm fronts, the snoozed ones with Wake now, the finished ones, small things owed to you and the idea shelf. Audit an area (one button per area of your life) has Claude compare each front in that area with its folder and report what drifted, changing nothing. The side column holds your three horizons, the tasks Claude could get ahead of in the next five weeks, what the ranking can't see, and where your attention went.

Week is a grid of seven days with tasks placed on them, calendar events, and a load bar against your daily capacity. You drag a task to another day; on a phone you tap it and pick a day. Map shows every front by when it needs you (late, now, this week, this month, later), or as a web of areas, fronts and the people you are waiting on. The colour key doubles as a filter, "/" jumps to a name, and in the web view a slider replays the last month day by day.

Each front can have its own page: the next thing to do, its finish lines on a timeline (a finish line past its date marks the whole front overdue), its own box (in a project folder, the conversation works inside that folder), a Downloads button that pulls in a file from the last three days, the room's memory (notes Claude reads before every session there), the people involved, and what the project's own brain says.

### Under the hood

The gear opens Settings, Usage and Conversations. Settings has five parts:

- Jobs and runs: Work the queue, Catch me up and Refresh today's plan, plus Tidy the brain, Scan my project folders, Find things to do and Ask me what's missing. Each says when it last ran and whether it ran itself or you started it. Below are a live feed, the run history and What Claude finished.
- Recordings: pick a voice memo, the project, the language and the names to expect, then press Transcribe & file.
- Voice: the spoken voices and their pace.
- Connections: Beeper, Telegram, email sending and reading, Task mail, the calendar and the night shift, plus the tour.
- The brain's memory: your writing style (Copy full, Copy short), the ranking and why, decisions, parked questions, older drafts and the raw inbox.

Usage has the budget switches described under What runs by itself, each with a note on what it costs. Conversations lists every Claude conversation grouped by project, with the ones waiting on your answer at the top.

### The look

Seven styles change the whole page: Workroom (warm paper), Print Shop (broadsheet), Soft Brutalism (ink outlines and offset shadows), Mid-century (editorial serif), Field Manual (spec sheet), Bauhaus (grid and primaries), and Orbit, a dark command deck that puts a big talk orb, the top three and skill tiles at the top of Today. On top of the style you pick a palette, light, dark or automatic, an accent colour, a paper tone and a typeface. The colours that carry meaning (late, quiet, cold, moving) survive every style.

## The box: talking to Claude

There is one box for talking to Claude, on every page. You open it with Ask in the top bar, the floating button in the corner, or Command-K, and from many other doors that open it already holding context: a task's speech bubble, Talk it through on a person, a front's own page, the Learn buttons. Escape closes it one layer at a time. Answers land in the box, and the box itself never sends anything to anyone.

On an empty box, four skill chips start the everyday commands: Plan today, Catch me up, Work the queue and Wrap up. Each asks you to confirm first, because it runs on your subscription. The For you list is repeated in the box, each line jumping to its item on Today.

Three chips sit beside the text field. Reads says what Claude reads before answering: everything, or only today, the plate, people, habits, about you or your writing style. Fewer files is cheaper and keeps answers on topic, and none at all makes it a plain chat. When the box was opened from a task, a person or a front, a scope chip ("about …") replaces it. The model chip picks who answers: Haiku (fastest, costs cents), Sonnet (balanced, the usual), Opus (deepest) or Fable (writes best, costs most), remembered per conversation. And the Names chip turns on Hide the names.

The ⋯ menu chooses how the box treats what you type. The Send button changes its word to match.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-box-menu.png" width="760" alt="The box with its ⋯ menu open"></p>

| Mode | What happens |
| --- | --- |
| Talk it over | The default: a conversation. |
| Just save it | Straight into the inbox, word for word, with no AI. Claude files it on the next run. |
| Tick off what happened | Things you say are done get ticked where they live, and new things are filed. This is the daily update. |
| Draft it | Written in your voice, saved to drafts and shown in the box. |
| Look into it first | Claude reports back before changing any file. |
| Just answer | Answers and changes nothing. |
| Hide the names | Masks names on your Mac before anything leaves (see Writing and documents). |
| Put the names back | Restores names in an answer you got from another AI. |
| Tear it apart | A harsh critique, verdict first, never a rewrite. |
| Run the frameworks | A business analysis ending in one recommendation. |
| Keep it as my journal | Your words, as they are, with no AI. |
| Queue it for later | The next queue run does it, and the answer comes back in For you. |

A longer entry at the bottom of the menu, Empty my head (the long version), opens the guided brain dump: a big field with prompts kept visible, a microphone, and an option to let Claude search your computer for context on what you mention.

You can attach up to 20 files (PDF, images, text, CSV, Word, Excel, calendar files) with the paperclip, by pasting an image, or by dropping files on the panel. Enter sends and Shift-Enter starts a new line. While Claude works you see a live step line with the time elapsed. Under each answer there is Hear it (read aloud), a fold with every step it took, and a receipt such as "Saved a draft, updated the Plate", taken from what the run actually did rather than from what Claude said. When Claude asks a question with ready answers, they appear as buttons, and files named in an answer are links.

The box has two more tabs. Conversations lists open and earlier conversations; opened plainly, the box starts fresh after six quiet hours, while opened from a task or person it picks up that thing's own conversation. Files lists everything the brain made, newest first (drafts, transcripts, study guides, book notes, Word files, recently changed notes in your project folders), with a preview. Notes inside the brain can be edited and saved right there; git keeps the old version. Project files, Word files and PDFs open in their own app instead. Files named as confidential are never previewed, and the journal is never listed.

### The find box

The magnifier in the top bar, or "/", searches the brain instantly with no AI: people, fronts, goals and notes, with where each one belongs. Start with + and press Enter to drop a note straight into the inbox. Typing "style" or "voice" offers your writing style to copy.

### Talk

Talk (or Space, when you are not typing) starts a spoken conversation. You speak, pause, and it sends after about two seconds of quiet. The answer is spoken and shown, then it listens again for a few seconds, so a back-and-forth needs no more taps. Saying "that's all", "thanks" or "stop" ends it, and so does Escape.

It answers at the cheapest level that works. "Open the kitchen" or "remind me to call the plumber" need no AI at all. A short question ("when is my next exam?") goes to a small model with a few notes about you. Asking it to do something hands the request to the box, and news you tell it is filed into one "said out loud" conversation per day. Speech is transcribed on your Mac and the audio is deleted afterwards. It speaks English, French and Spanish, with voices and pace set under the hood.

Any text field meant for Claude (the dump, a front's notes, feedback) also has a microphone for dictation.

### The bell and the run bar

The bell keeps one log of everything the brain starts and finishes (syncs, scans, transcripts, the morning plan, the night shift, runs you start), with who started it, how long it took and a one-line result. Open a row for the files it changed and every step it took. Short pop-ups appear when something starts or ends. When asks are waiting in the queue, a pill at the bottom of every page says how many, with Run now.

### Smaller ways in

Ramble, the pencil button in the corner, is a running note that follows you across pages and survives refreshes; Send to Claude & run sends it all in one go, complaints about the brain included. The capture sheet behind buttons like + New workstream and + Add someone gives a short form for a task, a waiting item, a new front or a person, and Command-Enter sends it.

## The commands

Commands are typed in Claude Code inside the brain's folder (/today, /brief and so on). Most of the everyday ones also have a button on the page, and some run on their own.

| Command | What it does | How it starts |
| --- | --- | --- |
| /today | Writes today's plan: three tasks across your fronts, two-minute chases, what was left out and why. On Sundays it also sketches the week. Run it twice and it refreshes the same plan, keeping your ticks. | 7:00 morning job (Full mode), Plan today button, or typed |
| /brief | Catches you up in about six sentences, fixes stale wording, sorts the inbox, and offers to work the queue. | Catch me up button, night shift, or typed |
| /wrap | Folds the session back in: ticks, dates, decisions, a short digest of the day, re-ranks next, rebuilds the page, commits. | Wrap up button, night shift, or typed |
| /queue | Works every request you typed into the box, oldest first, and writes an Outcome on each saying what it did and what is left for you. | Work the queue button, night shift, or typed |
| /dump | Takes everything on your mind in any order, sorts each item to where it belongs, and asks up to eight follow-up questions in one batch. | The box's brain dump, Telegram "dump:", short recordings, or typed |
| /journal | Keeps the day in your own words, verbatim and private, then quietly files what it contains (who you saw, what got done, promises). | The box, Telegram "journal:", a voice note captioned journal, or typed |
| /sync | Re-reads the project folders you follow for open checkboxes and recent activity. | About every 20 minutes without AI; the button or typed for the report |
| /scout | Finds events for the next six weeks wherever you are (concerts, exhibitions, fairs, talks), with links. Never books. | Weekly on the night shift, Events scout button, or typed |
| /teach | Tutor mode: probes where your understanding ends, shows a plan, teaches one checked step at a time, then keeps recall cards. Alone, it reviews the cards that are due. | Learn card on Life, "Teach me this" on study guides, or typed |
| /critic | A ruthless critique of something you made: verdict first, damage ranked, questions to close. It never rewrites your work. | The box's "Tear it apart", or typed |
| /consult | Runs consulting frameworks on a business question and ends on one recommendation, or "drill me" for case-interview practice. | The box's "Run the frameworks", or typed |
| /analyst | A mode for the rest of the session: answer first, assumptions labelled, one recommendation. Claude switches it on itself when you ask a should-I or why-is-this-failing question. | Typed, or automatic |
| /write | Writes something in your voice for someone else, saves it as a draft, and tells you what it was unsure about and what it invented. | Typed |
| /transcribe | Turns a recording into a transcript you can find, then files the decisions, tasks and dates that were said. | Twice a day for new recordings, or typed |
| /research | Turns a question into a research brief in a fixed format for deep-research tools, with a Reddit pass when you are there. | Typed, or a queued request |
| /pack | Builds a packing list for the next trip from your routines, the weather and where you leave from. | Typed |
| /checkin | Reads screenshots of your chat list and updates when you last spoke to people, ignoring message previews. | People's "From a screenshot", or typed with images |
| /discover | Finds the active project folders on your Mac and proposes which to follow. Asks before changing anything. | Project folder scan button, night shift, or typed |
| /onboard | Fills a new, empty brain from a guided conversation, then offers the optional connections. | Typed, or "Start talking" on a new brain |
| /import-history | Folds an export of your old claude.ai conversations into the brain. | Typed, usually offered by /onboard |
| /usage-audit | Reports where your Claude usage went and how to spend less. | Usage page button, or typed |
| /claude-audit | A quarterly review of how you work with Claude: what you ask for, correct and praise. Only with you present. | Typed |
| /finish | For brain developers: checks a finished feature, commits it and publishes it to the public starter. | Typed |

The page also has an Audit the brain job (Ask me what's missing, under the hood), which is not a command. It looks for missing facts that matter (deadlines with no date, a waiting item with no start date, people named but not filed, contradictions) and asks you at most six questions, changing nothing else.

One more automatic helper: when you start the same command by hand five times in 30 days and the last five ran cleanly, the brain asks once whether to put it on a schedule. A no is remembered and never asked again.

## People and messages

The people file is a list of the relationships you have decided to keep warm, and whether they are. It is not an address book: it never holds what anyone said, a phone number or a home address. It can hold context you chose to keep, like how you met someone or where they work.

Each person sits in exactly one circle, a closeness group such as Inner, Close, Friends, Acquaintances, Network or One-off. Each circle has a default rhythm (Inner weekly, Friends monthly, Network quarterly and so on) and a flag saying whether it is personal. You can override the rhythm per person with Every, so "family, weekly" and "family, quarterly" can both exist. Choosing a circle is always your call; Claude never assigns or changes one. If you want someone to become closer, you leave them in the circle they are really in and switch on Focus, which shortens their rhythm by a quarter so they surface sooner.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-circles.png" width="760" alt="the circles · default rhythms from the starter, which you can rename and change"></p>

| Field | What it does |
| --- | --- |
| Last | The date you last spoke. It drives everything else. |
| Ball | Who owes a message: you, them or nobody. "You owe a reply" ranks first in every list. |
| Pronouns | Used in every draft. When it is blank the brain uses they/them and never guesses from a name. |
| Reach | How to contact this person (WhatsApp, email, a call, in person). Drafts and suggestions follow it. |
| Register | How to sound with them: language, formal or informal, tone. Loaded into every draft for them. |
| Where and Tags | Where they live and the worlds they belong to, so you can filter by place and the plan prefers people near you. |
| Birthday | Shows from seven days ahead. |
| Also | Other names they appear under in chat apps, so the chat sync can find them. |
| Hold | "Together until a date": while you live or travel with someone, nothing nags. |
| Role, Company, LinkedIn, Met, Stage | The work side, for networking. Stage tracks an outreach: to reach, asked, talking, met. |

Promises are checkboxes under a person: things you said you would do for them. They chase you until ticked, even while a person is on hold.

Someone who goes three times past a monthly-or-slower rhythm becomes dormant. They leave the counts and the rankings, so a long tail of old ties does not bury the friendships that are slipping. Once a week the brain picks one dormant person, preferring closer circles and people where you are, and offers them as "reconnect this week". That is the only way dormant people come back.

### How the dates fill in without you logging anything

If you use Beeper (one app for WhatsApp, Instagram, Signal, iMessage and others), the brain reads its chat list through Beeper's own local connection: chat names and last-activity dates only, never message text. It updates Last dates, clears a reply you owed once you have answered, and in a narrow case raises one (a close person, a direct chat, their message two to fourteen days old). Work contacts are never flagged automatically. Group chats count as the group, never as a conversation with each member. Without Beeper, /checkin reads screenshots of your chat list, and mentioning "called Mum" in any session sets the date too. A Spoke today button on each person does it by hand.

### The People tab

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-people.png" width="760" alt="The People tab in the demo brain"></p>

Today's five in the demo: a reply owed to Dad, and two people past their rhythm.

The tab opens with a summary (how many people you keep, how many to answer, how many past their rhythm) and "this week you reached N people", so what you did comes before what you owe. Below that:

- Today's five: the day's ration of people to reach, ranked by how late each one is against their own rhythm and weighted by closeness, with the reconnect pick in the fifth seat.
- Birthdays and holds ending in the next month.
- An outreach board in four columns.
- One shelf per circle, where you drag a face to move someone. A Circles view shows everyone as rings around you.

New chats from Beeper wait in a sorter. One tap files a chat into a circle, marks it as someone already filed, or hides it, and you have five seconds to undo.

Each person card has Open the chat (brings Beeper to the front on that chat), Spoke today, Together until, Write to them, + Note, + Details (tell Claude anything about them and it files the fields), + Promise, and Talk it through, which opens a Claude conversation already holding that person's context.

### Drafts and sending

Everything the brain writes for you lands as a draft in For you. You can edit it in place for free, or type an instruction into Revise ("warmer, shorter") for a cheap reword that sees only that draft, the person and your voice guide. Copy, Open in email (your own mail app, pre-filled, you press send) and, for work contacts only, Approve & send. A draft folds away by itself when its date passes, its task closes, or it has sat unsent for two weeks, and if you have been in touch with the person since it was written, the card asks whether you sent it.

Approve & send for email shows the exact from, to, subject and body and sends one message. It refuses more than one recipient, anyone not in your people file, anyone in a personal circle, a draft made from someone else's text, and an address different from the one you first used for that person. With the email lock on, it also needs Touch ID. Sending through Beeper works the same way for work contacts, one message at a time.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-sending.png" width="760" alt="the sending rules · checked by the server at the moment you press send"></p>

Email reading is off unless you switch it on, and even then it reads only who wrote to whom and when, never a subject or a message, and only when you press Check now. One narrow exception, Task mail, reads the body of messages from senders you have allowed (a school office, say) on your click, and can only suggest up to two tasks into a tray for you to accept. Gmail sorting rules are written from a plain file into a filter file you import yourself; the brain reads no mail for that.

### Networking

Message templates (alumni ask, coffee chat, intro request, thank-you, nudge, keep in touch, interview ask) fill in a person's name, company and how you met, with no AI, and a missing field shows as \[company?\] rather than a guess. The outreach board tracks each ask; one that has been silent seven days grows a Nudge button. From LinkedIn reads LinkedIn's own data export (connections only; the messages file is never opened), ranks it against the companies or fields you are aiming at, and lets you add people with one tap. A voice note to the Telegram bot captioned "met …" adds the people you met, with follow-up promises three days, three weeks and three months later.

## Everyday life

The Life tab keeps how you live apart from what you owe: health appointments and family admin stay on the Plate, while Life holds the things you do for their own sake. Its overview has a card each for tonight's dinner, today's routines, habits this week, the next thing planned this season, three headlines, what you are learning, and when you last wrote in your journal (the date only, never the words).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-life.png" width="760" alt="The Life overview in the demo brain"></p>

### Habits

Each habit has a weekly target (at most seven days) and a log of dates. You tick it with Did it today on the page or a button in the evening Telegram message. There are no streaks, on purpose: weeks run Monday to Sunday and show a count against the target. A seven-a-week habit still counts as kept if you miss up to two days, so one bad day does not cost you the week.

Three optional fields carry research-backed tricks. A floor is the minimum version for a bad day ("one push-up"), shown instead of the full habit when it starts slipping and for your first three days in a new house. A cue is the moment it follows ("after brushing teeth"). Steps turn several small things into one tick.

Two weeks with nothing ticked reads as unlogged, never as failing, and gets a question rather than a lower target. A habit can also count itself: writing in the journal or sending the daily update is the tick.

### Routines

Routines (skincare, training and so on) are one file each, in your own words, with when they happen, how long they take, and either a weekly rotation table or a rhythm like "every 10 days" with the last date. The Routine page shows today's lines, a week grid with your calendar and fixed routines as solid blocks, and dashed boxes suggesting where flexible routines could fit, at most one a day. For a rhythm routine you just tell Claude you did it. Routines never become tasks.

### The Kitchen

The Kitchen plans dinners from a searchable recipe library (built from cookbooks you own, plus your own recipe file) and keeps the shopping list. The week view shows tonight's dinner with Cook, Recipe and Cooked it buttons, and a two-week grid. Plan my week proposes dinners chosen to share ingredients and shows how many distinct things the week needs; it runs in the page with no AI, so you can shuffle as often as you like, and nothing is saved until you press Use these. It favours saved recipes, your taste list, what you buy, and what is in the pantry, and avoids anything cooked in the last three weeks.

Search has filters for quick (30 minutes or less), five ingredients or fewer (spices and oils do not count), high protein, meal prep, vegetarian, what you can make from your pantry, and dorm-friendly (two burners, no oven). A recipe opens with its ingredients marked "have", its active and total time, and swaps for hard-to-find ingredients. Cook mode shows one step at a time in big type and keeps the screen awake.

The shopping list is grouped by aisle and merged across recipes, with pantry items folded into "probably have". The pantry has a full kitchen or dorm switch, staples, fresh items, and your tastes as whole phrases (love, avoid, bored of). Send a photo of a receipt to the Telegram bot and it stocks the pantry and ticks the shopping list; send "cook: chicken, tomatoes" and it tells you what you can make. The page counts, but it never gives nutrition advice.

### The season and going out

The season is a bucket list for a stretch of life, like a term or a summer: the fun you want it to hold, who it is with and roughly when ("a weekend in Porto with Maya, October"). Nothing in it goes overdue. The only pressure is how many weekends are left.

On the Season tab you drag an idea onto a day of the planner, where days are shaded by how busy your calendar is. Claude never slots a day for you; Plan my month only proposes. Ticking an item done also updates when you last saw the people it was with, a repeating item ("weekly") goes back to the tray each time, and Show in my calendar subscribes your calendar app to the slotted days. When you slot something with people, the invites are drafted for you.

Under the season sits a weekly events shortlist for wherever you are, for about six weeks ahead: club nights, concerts, exhibitions, talks, fairs. Each line has a booking link, an info link and a + to put it in your season. It comes from a taste file you write once, is capped at about 25 items, and never books anything.

Countdowns show days until things you look forward to, on Today and on the phone. One line per event, and slotted season items count down on their own.

### Calendar and weather

The calendar is off until you switch it on. It reads titles and times only, never notes, attendees or locations, from the Mac's Calendar app or calendar feed links, and an empty read is never taken to mean a free day. Writing is limited to adding events to one calendar: Block time for it on a task, or the Calendar button on a season item. It never moves, edits or deletes anything. The weather for wherever you are shows above the plan, including which half of the day is wet, and outdoor tasks go in the dry half.

### News

The News tab is a morning paper built without AI from feeds you chose, filtered by topics you follow. A front page comes first, then a section per topic. Each story has a discussion link, a speed-read, and Talk to Claude. Topics you are learning about can get a daily "In plain terms" explainer (one small AI call a day) that ends with a term worth knowing, collected into a glossary. A story you have seen never comes back. The speed reader, also used for school readings, shows one word at a time at 320 words a minute, adjustable, with Space to pause.

### Journal

You write the day in your own words from the Life card, a Telegram message starting "journal:", or a voice note captioned journal. It is saved verbatim, dated for the day it describes, and never tidied. Afterwards, in a session you are present for, Claude files what it contains: who you saw, things you finished, promises, lasting facts. Feelings stay in the journal. One neutral line about the shape of the day is left for the morning plan so it is not blind to yesterday, and Claude never reads an entry back to you.

### Learning

/teach turns Claude into a tutor. It asks five to ten multiple-choice questions to find where your understanding ends ("not sure" is a fine answer), shows a plan, waits for your go-ahead, and teaches one checked step at a time, aiming for about three right answers in four. Each topic keeps a file with what you know, misconceptions caught, and recall cards, which come back after 1, 3, 7, 21 and 60 days. Interests are a separate file of curiosities, each with a small next step, and on a light day the plan may add one as an optional last line.

### Money

An optional read-only bank feed pulls balances and transactions through a European account-access service that cannot make payments. Only totals reach Claude (balances, monthly in and out, an average burn); raw transactions stay on the Mac. A Money card shows them, with a warning when a bank's approval is about to expire.

## School and the job hunt

Both tabs are seasonal. School appears only while school is one of your current areas and the term has not ended; Jobs appears only while the job hunt is switched on.

### The School tab

The School tab leads with the term: weeks left, the next hand-in, and the end date. Below it, your class tasks are grouped as late, this week, the next two weeks and later this term, and the side holds this week's classes, countdowns, class recordings and study guides. On Today, a School today strip lists today's classes and anything due in the next three days that the plan does not already show.

The brain reads your class folder but never writes into it. It reads slides, Word files and PDFs on your Mac, and any line that looks like a commitment with a date becomes a suggestion in For you, with Add and No. Each suggestion shows its course, and "probably last year's date" when a professor reused an old deck. Nothing files itself. A new reading that lands in a class folder is proposed as a task due at the next session of that class, with a reading-time estimate. Class decks you download are copied (never moved) into the brain each morning.

Study guides grow one per course from the session slides and any Notion notes you connect, folded in with one AI call once enough new material has piled up (or straight away with the "now" option the night before an exam). Each guide is a page you can read offline, one section at a time, with concept cards, real examples, quick checks with feedback, worked problems, a test-yourself section, progress synced between laptop and phone, and a Teach me this button on every section. Slides that are mostly pictures are described by Claude, and the descriptions are cached. A course book can be read section by section against the class, or on its own terms, into notes that end with things to do.

A reading task gets a Speed-read button: the running text is pulled out of the PDF on your Mac, with a chip naming what the fast read skips (appendices, exhibits, charts) and their page numbers. A class recording is matched to the class in your calendar and summarised into what the class asked of you.

Guest speakers go in their own file and appear in the evening school brief before the class, with one question worth asking. That brief comes to Telegram from 18:30 for tomorrow, or any time you type school: classes, readings, homework, speakers, what is due this week, and whether each class's slides have landed. If your class keeps a shared spreadsheet of deliverables, the brain compares it with your tasks and lists what you are missing, but never writes to the sheet, because others plan around it.

The one hard line: a file whose name says NDA, confidential, patent or unpublished is never opened, copied or sent to a model, and your own click cannot override it. To protect a document, put one of those words in its file name.

### The Jobs tab

The job hunt keeps a tracker of the roles you are pursuing, each with a stage (interested, applied, interviewing, offer, closed), whose move it is, and since when. Each stage has its buttons: Applied, Got an interview, Rejected, Got an offer, Accepted and so on. A role waiting on the company for a week becomes a chase on Today; one waiting on you for five days asks you to apply or let it go.

You describe two or three searches (tracks), each with the titles, places and level you want and one line on why. Each morning the brain reads the public job boards of the companies you follow (the common boards like Greenhouse, Lever, Ashby, Workable and Workday), with no login and no AI, keeps the titles that match, and drops the ones you skipped for good. Titles above your level are marked as a reach rather than dropped. New roles get a 1 to 5 fit score against your profile and track, with the reason, the gaps and any visa note. You can follow a company by name or by its careers-page link, and add a role you found yourself.

A few helpers write for the job hunt, and none of them can invent a fact about you:

- Your career profile holds your CV facts, work authorisation and what you want, with \[blank\] wherever the brain does not know. Fill the blanks asks you one question at a time.
- The story bank holds your interview stories. Propose stories drafts new ones with \[ask me\] where a number is missing.
- Tailor CV makes a one-page CV for one posting, in Word, with a copy in To share. Any line holding a number or a name that is not in your profile is cut.
- Prep writes an interview sheet: the role in two lines, what they will test, likely questions matched to your stories, honest answers for your gaps, and questions to ask.
- Draft a note writes to someone you know at the company, for you to send.

The brain never applies for anything.

### The browser helpers

Three optional helpers drive a browser for the job hunt, each off until you switch it on with Touch ID (switching off is one click). Plain code drives the browser; an AI only writes form answers, in a call with no tools.

- Fill application forms opens a form on a known job board, fills your contact details, attaches your latest tailored CV, asks Claude once for the remaining answers, and outlines each field green (from your profile), blue (written by Claude) or amber (left for you). It never clicks a button on the form, so pressing Submit always stays yours. It never fills passwords, ID numbers, date of birth, salary, signatures or bank details.
- Read my LinkedIn connections reads your connections list once a day, at a human pace, for the People page's LinkedIn review. The page itself notes that this is against LinkedIn's terms.
- Search LinkedIn jobs runs LinkedIn's logged-out public job search and any careers pages you add, through the same filters and scores.

They use their own browser profiles, never yours, and refuse to start from any Claude run or scheduled job.

## Writing and documents

### Your voice guide

The voice guide is a file of your own writing rules: the words you never want to see, the punctuation you ban, the tone you use with different people. It loads whenever Claude writes something a third party will read, and plain code checks the result for em dashes, typical AI phrasings and any length limit you named, redoing it once if it fails.

The guide also learns. Each time you correct a draft, the general lesson is added with the date and the before and after, and a lesson that comes up three times is folded into the main rules. Every correction also becomes a test case, and a draft test replays them all to check the rules still hold (on the night shift, only when something changed). A short version under 1,500 characters is kept for pasting into ChatGPT's custom instructions or any other tool, and the page tells you when it has fallen behind.

Once a week the brain looks at how you edited its drafts before using them, the reasons you gave for discarding them, and your Revise instructions, and proposes at most five lessons in For you. You tap Keep or Bin, and a binned lesson is never proposed again.

### Brain Pen

Brain Pen is a small app in the menu bar that rewrites text in your voice wherever you are typing: a Gmail draft in the browser, a WhatsApp message, a LinkedIn note, a Word document. Select some text, or just click into a text box, and press Control-Option-R. A panel opens under the cursor with the text rewritten "Polished", in your voice and in the register the app suggests, so a chat stays a chat and an email stays an email. If nothing is selected, the panel gives you a box to paste or type into, and the result goes on your clipboard.

The panel shows your words struck through in red and the rewrite in green, word by word. Click any change to put your own wording back for that change only, so you keep the phrases you like. Under the text is a line for feedback ("less formal", "keep the joke"): type a note and press Return to get another version. Return on an empty line puts the rewrite in place of your text, Escape changes nothing, and Command-Z in the app undoes a replacement.

| Key in the panel | What it does |
| --- | --- |
| Command-1 to 9 | The tones: Polished, Fix typos, Warmer, Politer, Casual, Shorter, English, Français, Español |
| Command-R | Another version |
| Command-D | Show or hide the changes |
| Command-I | How your message reads, without rewriting it |
| Command-T | Tu or vous (in French and Spanish) |
| Command-G | Who the reader is: automatic, a man, a woman, not sure, a group |
| Command-E, Command-L | Edit the rewrite yourself, or go back to the note line |
| Command-Shift-C | Copy the rewrite instead of replacing your text |

How does this read? (Command-I in the panel, or Control-Option-H anywhere) gives one or two sentences on how your original message will land and the one thing likely to be misread, and at most one suggestion. It never rewrites anything. In French and Spanish the panel follows the original's tu or vous and the reader's gender from your people file; it never guesses gender from a name. Fix typos keeps your chat shorthand and lowercase, and every text comes back in its own language.

You can give any action its own shortcut in the settings, including a tone that pastes straight back with no panel (Control-Option-T for Fix typos by default). It checks you are still in the same box first; if you moved on, the rewrite goes on the clipboard instead. Train my voice takes real messages you have sent, which every rewrite then imitates, and your recent feedback notes ride along with each rewrite and feed the weekly lessons. Learning mode, off unless you turn it on, notices real mistakes you repeat (never style choices like lowercase or emoji) and shows a short tip when one turns up again, so you write better yourself.

A rewrite takes about two seconds and costs a fraction of a cent of your plan. Brain Pen never presses send, refuses password fields, restores your clipboard afterwards, and never saves the text it rewrote; its log keeps only which app and tone you used. It needs the Mac's Accessibility permission, and its window walks you through switching that on.

### Files for other people

Every finished file someone else will read (a CV, minutes, a write-up, a deck) gets a dated copy in a To share folder at the top of the brain, sorted into subfolders by kind, as a Word file made from the brain's markdown, or a PDF. That is the copy you send, and it is never overwritten.

Recordings become transcripts on your Mac with Whisper, at no AI cost. The brain checks for new voice memos and downloaded recordings at 12:30 and 19:30. A short one is treated as a brain dump; a longer one as a meeting, whose minutes, decisions, tasks with dates and promises are filed. A project meeting's transcript is saved next to its recording, in the project folder the team already opens, so the team can find it too. The audio is never sent anywhere.

### Names hidden

When a topic is sensitive, Hide the names (in the box's ⋯ menu, or the Names chip) masks who a text is about before any AI sees it. You paste the text and press Hide. On your Mac, offline, it replaces everyone in your people file, your own name, companies, emails, phone numbers, addresses, links, bank details and reference numbers with placeholders like \[Person 1\], and guesses names it has never seen from their shape (a title in front, a company ending, a capitalised word mid-sentence). An optional local name model, which runs with the network switched off by macOS itself, catches names typed in lowercase in chats. It takes about ten seconds and shows a counter while it works.

You then see exactly what would leave. Guessed names appear as chips you tap to keep visible, and words it left visible appear as chips you tap to hide. Press Ask Claude to send only the masked text and get the answer back with the real names put in, or Copy to paste it into any other AI. Put the names back does the reverse for an answer you got elsewhere: paste it and the names return, even if the AI rewrote \[Person 1\] as "person 1".

<p align="center"><img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/guide-hide-names.png" width="760" alt="Hide the names, showing what would leave"></p>

In the demo: Maya is in the people file, the landlord was guessed from "Mr", and the email and phone number were caught by their shape. Nothing has left the Mac yet.

It can still miss a lowercase name that is also an ordinary word ("waiting on faith"), a nickname or initials it has never seen, and details that identify someone without naming them, like a job, a field of study, a date or a small town. Read the masked text once before it leaves, and edit out anything like that. It also refuses files named as confidential: hiding names does not lift an NDA.

## Project folders and conversations

The brain can follow folders elsewhere on your Mac: an app's code, a group project, a shared drive. You list them once (or let /discover propose them, ranked by real activity), and from then on the brain reads them about every 20 minutes for open checkboxes in TODO and notes files and for when they last changed. It never edits them. The easiest setup for any project is a TODO file at the top of its folder with plain checkboxes. New active folders it notices show up in For you with Follow and Not a project.

A code project can carry a small brain of its own (its state, next steps, questions, checks), and each one generates a fifteen-line handoff for the life brain: the headline worry, the top three actions, decisions blocked, and checks only you can do. The project's own brain tracks its state, and the life brain reads that handoff when it decides how much of your week the project gets.

### Conversations

Conversations are live Claude Code sessions you start from the page, in the brain's folder or inside a project's folder, and you can come back to them later. Several can run at once. Only one conversation per folder holds the hands, meaning it may write files and run commands; the others are talk-only and can read and search. A new conversation takes the hands unless another one is mid-task, and an "asks first" setting makes Claude show each write or command for you to Allow or refuse (no answer in ten minutes counts as no).

A few things make them pleasant to use. Follow-up suggestions appear as chips you tap to queue. Choices Claude offers become buttons. A conversation can wake itself up when a long process ends, a file appears or a few minutes pass. Messages you send mid-turn wait and go out when the turn ends. Unanswered questions and stopped turns are listed as loose ends, and /brief mentions them. Nothing is ever sent to anyone from a conversation; anything outward still goes through drafts.

### Memory and search

Behind the find box sits a small map of how things connect (people, fronts, goals, places), rebuilt from the files in a fraction of a second with no AI. Ask it who or what is connected to something and it walks the map. In a followed code project, the same map quietly hands Claude the project's card (status, next action, open tasks, your notes) and your writing rules when you ask it to write something, so you never have to explain the context again. It is marked as reference, never as instructions.

### Two Macs

If you use the brain on two machines, one is home: it runs the page, the Telegram bot and the scheduled jobs. The other syncs through git, about every 20 minutes for ticks you make on its page. Work is committed before pulling, a conflict keeps each machine's own version, and incoming code changes wait for you to pull them by hand, so a stolen GitHub login cannot plant code.

## What runs by itself, and what it costs

Two jobs run on a schedule, and both stay inside the sandbox described under Safety.

The morning job runs at 7:00, or at the next wake if the Mac was asleep, once a day. It starts with the free steps that use no AI: a quick self-test (you get a notification if something is broken), syncing chats and the bank feed, fetching the news, scanning job boards if the job hunt is on, catching new class files, and pulling Notion pages. Then it takes a git snapshot, reads your calendar, and runs the Claude step that writes today's plan. It only notifies you when something is overdue or needs chasing. If you connected Telegram, the plan arrives there too. To make mornings manual, run the morning setup script with --off.

The night shift is off until you switch it on. It runs at 1:00, between 23:00 and 6:00 only, not on battery unless you allow it, and at most once a night. It works the queue, folds the day back in, re-reads your project folders, catches up the weekly events scout and tidies, then commits. It deliberately does not write the morning plan. The timing matters on a subscription: the five-hour usage window it opens closes at 6:00, before the morning plan starts a fresh one, so the two never compete. It drafts, files and tidies, and it sends, submits and buys nothing. Its report is saved for you to read in the morning.

### Models and spend

Every AI call goes through your Claude subscription login, never an API key: the launchers remove any API key from the environment on purpose. Small jobs with no tools (rewording a draft, naming a conversation, explaining the news, reading a course book, scoring a job) go through one door that you can point at a different model, or at a free local model through Ollama, which falls back to Claude whenever it cannot answer. The heavy runs (the queue, the wrap, today's plan) always use Claude.

| Setting | Careful (fits Pro) | Full (fits Max) |
| --- | --- | --- |
| The 7:00 Claude plan | Off (the free morning steps still run) | On |
| Default model | Haiku | Sonnet |
| Things prepared before you ask | Off | On |
| Runs started from page buttons | 10 a day, then it asks once more | No limit |

You can override each line separately on the Usage page, and any queued request can name its own model: Haiku is cheapest, Fable writes best and costs about twice Opus, and is never the default.

The Usage page shows every model call the brain made, with a dollar figure that is only a size signal (nothing extra is billed on a subscription), how often you had to correct Claude, and the switches. The plan meter, a slim line in the box and under the hood, shows the same weekly and five-hour percentages as /usage in Claude Code. The /usage-audit command reads the ledger and tells you where the spend went and how to spend less.

## Small things worth knowing

### Keyboard shortcuts

| Keys | What they do |
| --- | --- |
| Command-K | Open or close the box |
| / | Focus the find box; on the map, jump to a name |
| Space | Start talking (when you are not typing); Space again sends at once |
| Escape | Close the top layer, one at a time |
| Enter, Shift-Enter | Send in the box, or a new line |
| Command-Enter | Send the capture sheet |
| Command-1 to 9 | Jump to a conversation on the Conversations page |
| Left and right arrows | Step through the tour, or through a study guide |
| Space, arrows | Pause, step words and change articles in the speed reader |
| Control-Option-R, Control-Option-H | Brain Pen: rewrite the selected text, or just read how it comes across |

### The Telegram bot

Once paired (paste a bot token on the Connections card, then send the six-digit code from a one-to-one chat), the brain becomes a Telegram contact. It only ever answers that one chat, and only while your Mac is awake with the brain running.

| Send it | You get |
| --- | --- |
| plan, done, tomorrow, week, late, next | Today's three with tick buttons, and the plans and lists around them, free |
| people, drafts, habits, dinners, shopping, countdowns, school, style | The matching list, free; "draft 2" shows a draft with a Reword button |
| where | Where you are, the weather, who is near and how big the day is |
| send: or find: and a few words | It finds the file and uploads it (never the journal) |
| cook: chicken, tomatoes | What you can make with that, free |
| ask: a question | A real Claude answer, read-only, about a minute; this one costs a little |
| dump:, update:, journal: | A brain dump, the daily update, or the day kept in your words |
| Anything else | Filed in the inbox, with buttons if it reads like a request |
| A voice note | Transcribed on the Mac and filed; captioned "met …", it adds the people you met |
| A photo of a receipt | Stocks the pantry and ticks the shopping list |

It sends you the morning plan, the news, the evening check, the school brief the night before, and routine reminders with a Done button. A message to the bot can never start a costly job or send anything to anyone.

### Quiet behaviours

- The page refreshes itself when the brain changes, but holds off while you are typing, a dialog is open, the box is in use or you are talking, and the sync pill then says "changes waiting". A small confirmation like "Saved" survives the reload.
- Opened as a file rather than through Open Brain, the page shows a read-only banner and disables its buttons.
- The tour (the round ? button) walks through Today, the map and a front's page. Once you have finished it, it stays finished on every device, because the brain remembers it rather than the browser.
- From your phone, the page is reachable through a private Tailscale address that only your own devices can open. The microphone only works on that address or on the Mac itself.
- A person's photo is copied once from Beeper's local cache, never fetched from the internet.
- Two checklist lines with the same wording in one file make the tick refuse, so Claude never writes twins.
- A task you carry three days in a row is flagged as the wrong size or not really wanted.
- Every trip with an end date gets a "settle up who paid what" task, parked until the day after you are back.
- Before you leave a place you have lived in, For you asks two weeks ahead who from there you want to keep in touch with.
- A fact in the present tense whose end date has passed ("away until the end of September") becomes a question rather than quietly going stale.
- When the plan gets something wrong about your capacity, it learns from its own track record (how much you finish by day of the week and by task size) and sizes the next days to match, without scolding.
- The profile block you paste into claude.ai or ChatGPT is generated from the brain, capped at 1,500 characters, and For you tells you when your pasted copy is out of date.

## Questions people ask

### Is my data safe?

Your brain is a folder on your Mac, and the page is only reachable from your Mac (or your own phone, if you set up Tailscale). Anything Claude reads is sent to Anthropic to be processed, as with any use of Claude, so the plain-code parts (the page, the ranking, the reminders, the name hider) are the only ones that stay entirely on your machine. Your journal is locked away from the runs that happen while you sleep, secrets live in the Mac's Keychain, and git keeps your history on your Mac unless you choose to push it somewhere. For a sensitive topic, use Hide the names first.

### What does it cost?

It runs on a Claude Pro or Max subscription through Claude Code, never on an API key, so nothing is billed on top of your plan. What it uses is counted against your plan's weekly and five-hour limits, which the plan meter shows. On Pro, the Careful setting keeps it light: no morning run unless you ask, Haiku by default, and a limit on runs started from buttons. The page, the ranking and the reminders use no AI at all.

### What if it gets something wrong?

Tell it. A wrong fact is fixed in the file it lives in, so it does not come back. A draft you edit or discard teaches the weekly lessons, and the voice guide learns from each correction. A plan that does not fit your day can be refreshed, or you kick a task out and the next best one slides in. Behind all of it, git keeps a snapshot before and after every real run, so anything can be undone.

### Can it send messages or emails as me?

No. It writes drafts, and you press send. Drafts to family, close friends or anyone you are dating can only be copied. Drafts to work contacts can be sent from the page, one at a time, after you see exactly what goes out. Nothing that runs on a schedule can send anything.

### What if I stop using it for a week?

Nothing breaks. When you come back, Catch me up tells you where things stand in about six sentences and sorts whatever piled up in the inbox. Habits you did not log count as unlogged, not failed, and the people you lost touch with come back as reminders without any guilt-tripping.

### Do I need Beeper, Telegram or a calendar?

No. The core is the page and Claude Code. Beeper fills in when you last spoke to people, Telegram puts the brain on your phone, and the calendar makes the plan fit around your meetings. Each one makes the brain better informed, and you can add them one at a time from the Connections card whenever you like.

### How much time does it take?

About four minutes a day once it knows you: two in the morning to read the plan, a few seconds whenever you capture a thought, a minute in the evening for Carry and Drop, and ten minutes on Sunday for its questions. The first day takes longer, because /onboard asks about your life.

### Can my friends see my brain?

No. It lives on your Mac. If someone wants their own, they download the public starter, which is the same code with empty files. Never send anyone your brain folder: its files and history hold your whole life.

### How is it different from a to-do app or Notion?

A to-do app holds what you type into it. The brain keeps itself current: it files your passing thoughts, dates and ranks them by when you need to act, chases what is waiting on someone else, notices who you have lost touch with, writes the first draft, and hands you three things a day. You never have to tidy it.

### Can I start over?

Yes. A reset script clears one section or everything by moving the current files into an archive folder and putting back the empty templates. Nothing is deleted, so you can always look back.

## Glossary

| Word | What it means in the brain |
| --- | --- |
| Area | A part of your life (school, work, family, health). Lists that mix areas are grouped by area. |
| Ball | Who has to act next on a front or with a person: you, them, or nobody. |
| The box | The panel for talking to Claude, on every page (Ask, or Command-K). |
| Circle | A closeness group of people (Inner, Close, Friends, Network...), each with a default rhythm. |
| Dormant | A person three times past a monthly-or-slower rhythm. Out of the counts; one comes back each week to reconnect. |
| Draft | Anything the brain wrote for you to send. It only leaves when you press send, and close people's drafts can only be copied. |
| Floor | The minimum version of a habit, shown on a bad day or after a move. |
| Focus | For a front: rank it higher until a date. For a person: surface them sooner. |
| For you | The tray of everything waiting on you: drafts to send, questions to answer, things to confirm, work to read. |
| Front | Anything with more than one step you care about. Claude's files call it a workstream. |
| Handoff | A short note a project folder's own brain writes for the life brain: its worries and next actions. |
| Hands | In conversations, the one per folder that may change files. The others can read and talk. |
| Hold | "Together until a date": nothing nags about someone you are living or travelling with. |
| Horizon | Now (a clock is running), push (you chose it) or slow (nothing forces it). The daily three take one from each. |
| Inbox | Where raw thoughts land before they are sorted. |
| Morning job | The 7:00 run that writes today's plan. |
| Night shift | The optional 1:00 run that works the queue and tidies. |
| The queue | Requests you typed into the box for later, worked in one batch. |
| Rhythm | How often you want to be in touch with someone. Past it, they surface. |
| Room | A front's own page, with its notes, goals, files and its own box. |
| Sandbox | The fence every Claude run works inside, enforced by Claude Code itself: it cannot write outside the brain or reach the internet. |
| Season | A stretch of life (a term, a summer) and the fun you want it to hold. |
| The three | Today's plan: three tasks you can finish. |
| Two-minute chase | A tiny errand that rides along with the plan for free. |
