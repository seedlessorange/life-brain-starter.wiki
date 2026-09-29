# Talking to it

## Start here

| | |
|---|---|
| [Home](Home) | Start of the wiki. |
| [Installing](Installing) | Python, Claude Code, and the double-click that starts it. |
| [The page](The-page) | The five places, the box and For you, with screenshots. |
| **Talking to it** | Speak to the brain and hear it answer. |
| **Commands** | `/onboard`, `/today`, `/brief`, `/wrap` and the rest. |
| [How it works](How-it-works) | The files, the fields, and what makes something go red. |
| [The seven looks](The-seven-looks) | Same brain, seven skins. |
| [Connections](Connections) | Chats, calendar, Telegram, email, voice memos, the night shift. |
| [Privacy and boundaries](Privacy-and-boundaries) | What stays on your machine, and what Claude is never allowed to do. |
| [Troubleshooting](Troubleshooting) | When the page will not load or a workstream will not show. |

The small orb in the bar, beside ✦ Ask, is a microphone. Tap it and speak, or press Space anywhere you are not typing. It waits for a real pause before it answers, a little over two seconds, and longer once you are well into a thought. Then it listens again in case you reply, so a conversation needs no more taps.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/talk-button.png" width="380" alt="The Talk button in the bar: a small live orb in a ring, with its state beside it.">
</p>

In the [Orbit look](The-seven-looks) the orb in the middle of Today is the voice itself. Tap it, or press Space, and the conversation happens right there: the orb steps back while you talk so the words have room.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/voice-deck.png" width="900" alt="The Orbit deck during a spoken exchange: the request, the brain's reply, Noted, and the End the conversation button under it.">
</p>

## Ending a conversation

Say "that's all", "thanks, bye" or "c'est tout", press Esc, or press End the conversation under the words. You can also just stop talking: when a reply gets silence back, or only background noise, the conversation ends there. Noise is dropped before anything answers it, such as a hum that Whisper mistakes for a sentence in a language you do not speak.

The page never refreshes while a conversation is going, even when what you said has just changed the files behind it.

## What it does with what you say

Talk to it the way you would to a person. It works out whether you are asking, telling, thinking out loud or giving it a job.

**Asking.** Each question goes to the cheapest level that can answer it. Some need no model at all: "show me the kitchen" opens that page, and a question your files answer directly, such as what is on tomorrow, is read out as it is. Anything else goes to a small model with no tools, Haiku by default, kept running while you talk so each answer starts in about a second. It reads a short pack of your notes (today's plan, the next hour, the week, who is waiting on whom) and answers in a sentence or two, in the language you used. The full text stays on screen.

**Telling.** "I sent the invoice to Kestrel" or "Dad's appointment moved to Friday" is news, and it is filed straight away. The brain says it is noted, and a conversation in the box, called Said out loud with the day's date, takes your words and updates the files, ticking the task or moving the date. A button under the reply opens that conversation so you can watch it happen.

**Thinking out loud.** A long ramble, more than about sixty words, is sorted the way `/dump` sorts a typed one. Tasks, people, dates and ideas each go where they belong.

**Asking it to do something.** Drafting a message or looking into a question needs Claude's tools, so the same conversation in the box does the work, and the brain says "On it".

"Remind me to call the accountant" goes to your inbox without a model. If the box is busy with something else when you speak, what you said waits in the queue and is handled next.

Everything you say and everything it answers is kept, one file per day, in `brain/voice/`. Ask "what did you tell me yesterday?" and it reads that back.

## On Telegram

Send the bot a voice note under a minute that asks something, and the answer comes back as a message and as a voice note. A voice note that does not ask anything is filed the way it always was, and a forwarded one is never answered, since it is someone else's voice.

## Choosing the voice

Under the hood, Voice, pick a voice for each language and a pace, and press ▸ Hear it to try one.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/voice-picker.png" width="700" alt="The Voice section under the hood: a voice for English, one for French, a pace, and Hear it buttons.">
</p>

Out of the box it speaks with your Mac's own voices, and it picks the best one installed. A Premium voice from System Settings, Accessibility, Spoken Content is used as soon as it is there. For a more natural voice, install Kokoro, below.

## Setting it up

The voice needs a Mac with Apple silicon, and the Whisper that [voice memos](Connections) use. Two optional installs make it better.

Kokoro, a better voice, goes in its own environment inside the brain so it never touches anything else:

```
python3 -m venv brain/.speech/env
brain/.speech/env/bin/pip install kokoro-onnx
```

Then download `kokoro-v1.0.onnx` and `voices-v1.0.bin` from the kokoro-onnx releases on GitHub into `brain/.speech/models/`. The brain finds it on its own.

A faster Whisper for short clips: download `mlx-community/whisper-large-v3-turbo` with the Python that has mlx_whisper, then set `voice.whisper_model` in `brain/config.json` to that name. Long recordings keep the careful model.

The languages it listens for are `voice.languages` in the same file. Left out, it hears English, French and Spanish. List your own, such as `["en", "de"]`, or set it to `[]` to accept any language and give up the noise filter that goes with it.

## What stays on your machine

Hearing and speaking both run on your Mac: Whisper turns your voice into words, and Kokoro or the Mac turns the answer back into sound. The recording is deleted once it is transcribed. The words themselves go to Claude to be answered, exactly like anything you type in the box. More in [Privacy and boundaries](Privacy-and-boundaries).

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · Talking to it · [Commands](Commands) · [How it works](How-it-works) · [The seven looks](The-seven-looks) · [Connections](Connections) · [Privacy and boundaries](Privacy-and-boundaries) · [Troubleshooting](Troubleshooting)

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-waving.png" width="110" align="right" alt="">
